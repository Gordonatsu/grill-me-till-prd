# Domain Languages

Computer languages influence how you think about a problem, and how you think about communicating. Every language comes with a list of features — static versus dynamic typing, early versus late binding, inheritance models — all of which may suggest or obscure certain solutions. Designing a solution with one language in mind produces different results than a solution based on another. Conversely, and more importantly, **the language of the problem domain may also suggest a programming solution.**

We always try to write code using the vocabulary of the application domain. In some cases, we can go to the next level and actually program using the vocabulary, syntax and semantics — the language — of the domain.

**Program Close to the Problem domain** (Tip 17). By coding at a higher level of abstraction, you are free to concentrate on solving domain problems, and can ignore petty implementation details.

## Recognising the opportunity

Listen to the users of a proposed system. They may be able to tell you exactly how it should work:

> Listen for transactions defined by ABC Regulation 12.3 on a set of X.25 lines, translate them to XYZ Company's format 43B, retransmit them on the satellite uplink, and store for future analysis.

If your users have a number of such **well-bounded statements**, invent a mini-language tailored to the application domain that expresses exactly what they want:

```
From X25LINE1 (Format=ABC123) {
    Put TELSTAR1 (Format=XYZ43B);
    Store DB;
}
```

This language need not be executable. Initially, it could be simply a way of capturing the user's requirements — a specification. However, you may want to consider taking this a step further and actually implementing the language. Your specification has become executable code.

**The payoff test:** when a new requirement arrives — transactions with negative balances shouldn't be stored, and should be sent back on the X.25 lines in the original format — how much do you change?

```
From X25LINE1 (Format=ABC123) {
    if (ABC123.balance < 0) {
        Put X25LINE1 (Format=ABC123);
    }
    else {
        Put TELSTAR1 (Format=XYZ43B);
        Store DB;
    }
}
```

If the answer is "a few lines in the domain language, no recompile", the mini-language has paid for itself.

## Who the users are

Remember that there are many users of an application:

- The **end user**, who understands the business rules and the required outputs.
- **Secondary users**: operations staff, configuration and test managers, support and maintenance programmers, and future generations of developers.

Each of these users has their own problem domain, and you can generate mini-environments and languages for all of them.

## Domain-specific errors

If you are writing in the problem domain, you can also perform domain-specific validation, reporting problems in terms your users can understand.

Suppose the user misspelled the format name:

```
From X25LINE1 (Format=AB123)
```

In a general-purpose programming language you might receive a general-purpose error message:

```
Syntax error: undeclared identifier
```

With a mini-language, you can issue an error message using the vocabulary of the domain:

```
"AB123" is not a format. Known formats are ABC123, XYZ43B, PDQB, and 42.
```

**Test:** pick the last three errors your system produced. Would the person who has to act on them recognise every word?

## Implementing a mini-language

**Line-oriented, easily parsed format.** At its simplest, and in practice the form used more than any other. Parse it with `switch` statements, or regular expressions in a scripting language. Design it so that adding a new command is simple.

**A more complex language with a formal syntax.** The trick is to define the syntax first using a notation such as BNF. Once you have your grammar specified, it is normally trivial to convert it into the input syntax for a parser generator. Once you know the syntax, it is really not a lot of work to write simple mini-languages.

**Extend an existing one.** Integrate application-level functionality with an embedded scripting language and write in the domain's vocabulary:

```python
record = X25LINE1.get(format=ABC123)
if record.balance < 0:
    X25LINE1.put(record, format=ABC123)
else:
    TELSTAR1.put(record, format=XYZ43B)
    DB.store(record)
```

## Data languages and imperative languages

**Data languages** produce some form of data structure used by an application. These languages are often used to represent configuration information.

A mail-routing configuration file is a data language; so is a resource file that describes menus, widgets and dialog boxes. Both are used in exactly the same way — compiled or read to generate a data structure. Readability varies wildly between them; the readable ones win.

**Imperative languages** take this a step further. The language is actually executed, and so can contain statements, control constructs and the like.

You can use your own imperative languages to ease program maintenance. A common case: integrating information from a legacy application into a new GUI by screen scraping — your application connects to the mainframe as if it were a regular human user, issuing keystrokes and "reading" the responses. Script the interaction in a mini-language:

```
locate prompt "SSN:"
type "%s" social_security_number
type enter

waitfor keyboardunlock

if text_at(10,14) is "INVALID SSN" return bad_ssn
if text_at(10,14) is "DUPLICATE SSN" return dup_ssn
# etc...
```

When the application determines it is time to enter a Social Security number, it invokes the interpreter on this script, which then controls the transaction. If the interpreter is embedded within the application, the two can even share data directly, via a callback mechanism.

Here you are programming in the maintenance programmer's domain. When the mainframe application changes and the fields move around, the programmer simply updates your high-level description rather than grovelling around in low-level code.

## Stand-alone and embedded languages

A mini-language doesn't have to be used directly by the application to be useful. Many times you may use a specification language to create artifacts — including metadata — that are compiled, read in, or otherwise used by the program itself.

Example: invent a common language to express a database schema, then generate all the forms of it you need — SQL, application types, web pages, markup, and others. The application doesn't use the specification directly, but it relies on the output produced from it.

It is also common to embed high-level imperative languages directly into your application, so that they execute when your code runs. This is a powerful capability: you can change your application's behaviour by changing the scripts it reads, all without compiling. This can significantly simplify maintenance in a dynamic application domain.

## Easy development or easy maintenance?

Since it takes extra effort to implement, why would you choose a more complex grammar?

The trade-off is **extendibility and maintenance**. While the code for parsing a "real" language may be harder to write, it will be much easier for people to understand, and to extend in the future with new features and functionality. Languages that are too simple may be easy to parse, but can be cryptic.

Given that most applications exceed their expected lifetimes, you're probably better off biting the bullet and adopting the more complex and readable language up front. The initial effort will be repaid many times in reduced support and maintenance costs.

## Challenges

- Could some of the requirements of your current project be expressed in a domain-specific language? Would it be possible to write a compiler or translator that could generate most of the code required?
- If you decide to adopt mini-languages as a way of programming closer to the problem domain, you're accepting that some effort will be required to implement them. Can you see ways in which the framework you develop for one project can be reused in others?

## Source

- Domain Languages; Program Close to the Problem domain — Ch2 §Domain Languages; Tip 17
- Domain-Specific Errors — Ch2 §Domain Languages; Tip 17
- Implementing a Mini-Language — Ch2 §Domain Languages
- Data Languages and Imperative Languages — Ch2 §Domain Languages
- Stand-Alone and Embedded Languages — Ch2 §Domain Languages
- Easy Development or Easy Maintenance? — Ch2 §Domain Languages
