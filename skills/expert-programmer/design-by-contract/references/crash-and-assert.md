# Dead Programs, Assertions and Exceptions

## Dead Programs Tell No Lies

Have you noticed that sometimes other people can detect that things aren't well with you before you're aware of the problem yourself? It is the same with other people's code. If something is starting to go awry with one of your programs, sometimes it is a library routine that catches it first — a stray pointer has caused you to overwrite a file handle with something meaningless, and the next call to read will catch it; a buffer overrun has trashed a counter you are about to use to determine how much memory to allocate; a logic error a couple of million instructions ago means the selector for a case statement is no longer the expected 1, 2 or 3, and you hit the `default` case.

It is easy to fall into the "it can't happen" mentality. Most of us have written code that didn't check that a file closed successfully, or that a trace statement got written as we expected. And all things being equal, it is likely we didn't need to — the code wouldn't fail under any normal conditions. But we are coding defensively.

**All errors give you information.** You could convince yourself that the error can't happen, and choose to ignore it. Instead, Pragmatic Programmers tell themselves that if there is an error, something very, very bad has happened.

**Crash Early** (Tip 32). Crash, don't trash.

### Why crashing is often the best thing you can do

One of the benefits of detecting problems as soon as you can is that you can crash earlier. And many times, crashing your program is the best thing you can do. The alternative may be to continue, writing corrupted data to some vital database or commanding the washing machine into its twentieth consecutive spin cycle.

Many runtimes already embrace this philosophy: when something unexpected happens, they throw an exception that, if uncaught, percolates to the top of the program and halts it, displaying a stack trace. Do the same in other languages. If you don't have an exception mechanism, or your libraries don't throw exceptions, handle the errors yourself — wrap calls that should never fail:

```c
#define CHECK(LINE, EXPECTED)                 \
{ int rc = LINE;                              \
  if (rc != EXPECTED)                         \
    ut_abort(__FILE__, __LINE__, #LINE, rc, EXPECTED); }

void ut_abort(char *file, int ln, char *line, int rc, int exp) {
    fprintf(stderr, "%s line %d\n'%s': expected %d, got %d\n",
            file, ln, line, exp, rc);
    exit(1);
}

CHECK(stat("/tmp", &stat_buff), 0);
```

If it should fail, you get a message on stderr:

```
source.c line 19
'stat("/tmp", &stat_buff)': expected 0, got -1
```

### When crashing is inappropriate

Clearly it is sometimes inappropriate simply to exit a running program. You may have claimed resources that might not get released, or you may need to write log messages, tidy up open transactions, or interact with other processes.

However, the basic principle stays the same — when your code discovers that something that was supposed to be impossible just happened, your program is no longer viable. Anything it does from this point forward becomes suspect, so terminate it as soon as possible. **A dead program normally does a lot less damage than a crippled one.**

**Rule of thumb:** give every `case`/`switch` statement a `default` clause. You want to know when the "impossible" has happened.

## Assertive Programming

There is a mantra that every programmer must memorize early: *THIS CAN NEVER HAPPEN…* "This code won't be used 30 years from now, so two-digit dates are fine." "This application will never be used abroad, so why internationalize it?" "count can't be negative." "This printf can't fail."

Let's not practice this kind of self-deception, particularly when coding.

**If It Can't Happen, Use Assertions to Ensure That It Won't** (Tip 33).

Whenever you find yourself thinking "but of course that could never happen," add code to check it. The easiest way to do this is with assertions.

```c
void writeString(char *string) {
    assert(string != NULL);
    ...
}
```

Assertions are also useful checks on an algorithm's operation — you wrote a clever sort algorithm, so check that it works:

```c
for (int i = 0; i < num_entries-1; i++) {
    assert(sorted[i] <= sorted[i+1]);
}
```

### Rules for assertions

- **No side effects in the condition.** The code you add to detect errors must not create new errors. This is a kind of Heisenbug — debugging that changes the behaviour of the system being debugged.

  ```java
  // Wrong: the ASSERT advances the iterator
  while (iter.hasMoreElements()) {
      Test.ASSERT(iter.nextElement() != null);
      Object obj = iter.nextElement();
      // ...
  }

  // Right: fetch first, then assert
  while (iter.hasMoreElements()) {
      Object obj = iter.nextElement();
      Test.ASSERT(obj != null);
      // ...
  }
  ```

- **Never put code that must be executed into an assert.** Assertions may be turned off at compile time.
- **Never use assertions in place of real error handling.** Assertions check for things that should never happen.

  ```c
  printf("Enter 'Y' or 'N': ");   /* bad idea! */
  ch = getchar();
  assert((ch == 'Y') || (ch == 'N'));
  ```

- **Your assertion failure need not call `exit`.** If you need to free resources, have an assertion failure generate an exception, jump to an exit point, or call an error handler. Just make sure the code you execute in those dying milliseconds doesn't rely on the information that triggered the assertion failure in the first place.

### Leave assertions turned on

There is a common misunderstanding, promulgated by the people who write compilers and language environments: assertions add overhead; because they check for things that should never happen, they will only be triggered by a bug; once the code has been tested and shipped they are no longer needed and should be turned off to make the code run faster.

There are two patently wrong assumptions here:

1. **They assume that testing finds all the bugs.** In reality, for any complex program you are unlikely to test even a minuscule percentage of the permutations your code will be put through.
2. **The optimists forget that your program runs in a dangerous world.** During testing, rats probably won't gnaw through a communications cable, someone playing a game won't exhaust memory, and log files won't fill the hard drive. These things might happen in production. Your first line of defence is checking for any possible error; your second is using assertions to try to detect those you've missed.

Turning off assertions when you deliver a program to production is like crossing a high wire without a net because you once made it across in practice. There's dramatic value, but it's hard to get life insurance.

**Even if you do have performance issues, turn off only those assertions that really hit you.** A sort check may be a critical part of your application and may need to be fast; adding the check means another pass through the data, which might be unacceptable. Make that particular check optional — but leave the rest in.

## When to Use Exceptions

Checking for every possible error can lead to ugly code: the normal logic ends up totally obscured by error handling, particularly if you subscribe to the "a routine must have a single return statement" school (we don't).

```java
// Error handling obscures the flow
retcode = OK;
if (socket.read(name) != OK) { retcode = BAD_READ; }
else {
    processName(name);
    if (socket.read(address) != OK) { retcode = BAD_READ; }
    else {
        processAddress(address);
        // etc, etc...
    }
}
return retcode;
```

With exceptions, the normal flow of control is clear, and all the error handling moves off to a single place:

```java
retcode = OK;
try {
    socket.read(name);
    process(name);
    socket.read(address);
    processAddress(address);
    // etc, etc...
} catch (IOException e) {
    retcode = BAD_READ;
    logger.log("Error reading individual: " + e.getMessage());
}
return retcode;
```

### What is exceptional?

Exceptions should rarely be used as part of a program's normal flow; reserve them for unexpected events.

**The test:** assume that an uncaught exception will terminate your program, and ask yourself, *"Will this code still run if I remove all the exception handlers?"* If the answer is "no," then maybe exceptions are being used in nonexceptional circumstances.

**The decision rule — "it depends":**

- If the file **should have been there**, then an exception is warranted. Something unexpected happened — a file you were expecting to exist seems to have disappeared.

  ```java
  public void openPasswd() throws FileNotFoundException {
      // This may throw FileNotFoundException...
      ipstream = new FileInputStream("/etc/passwd");
      // ...
  }
  ```

- If you have **no idea whether the file should exist**, then it doesn't seem exceptional if you can't find it, and an error return is appropriate. Note that the underlying open call can still generate an exception — but only under truly exceptional circumstances; simply trying to open a file that does not exist generates a conventional error return.

  ```java
  public boolean openUserFile(String name) throws FileNotFoundException {
      File f = new File(name);
      if (!f.exists()) { return false; }
      ipstream = new FileInputStream(f);
      return true;
  }
  ```

**Use Exceptions for Exceptional Problems** (Tip 34). An exception represents an immediate, nonlocal transfer of control — a kind of cascading goto. Programs that use exceptions as part of their normal processing suffer from all the readability and maintainability problems of classic spaghetti code. These programs break encapsulation: routines and their callers are more tightly coupled via exception handling.

### Error handlers are an alternative

An error handler is a routine that is called when an error is detected. You can register a routine to handle a specific category of errors; when one of these errors occurs, the handler will be called.

Use error handlers either instead of or alongside exceptions when exception handling becomes tedious and makes it difficult to write code that works both locally and remotely — for example, wrap remote objects in a class that is not remote, implementing an error handler interface so client code can register a routine to be called when a remote exception is detected.

## Source

- Dead Programs Tell No Lies; Crash Early — Ch4 §Dead Programs Tell No Lies; Tip 32
- Assertive Programming; If It Can't Happen, Use Assertions to Ensure That It Won't — Ch4 §Assertive Programming; Tip 33
- Leave Assertions Turned On; Assertion and Side Effects — Ch4 §Assertive Programming; Tip 33
- When to Use Exceptions; What Is Exceptional?; Use Exceptions for Exceptional Problems — Ch4 §When to Use Exceptions; Tip 34
- Error Handlers Are an Alternative — Ch4 §When to Use Exceptions
