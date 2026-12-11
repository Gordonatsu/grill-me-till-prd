# Separation of duty, insiders and internal controls

## Dual control versus functional separation

**Dual control** (multi-party authorisation): two or more principals act together to authorise one transaction. The classic military example is two officers turning keys simultaneously in consoles too far apart for either to reach both locks. The classic civilian example is a bank letter of guarantee — the bank undertakes to carry the loss if a loan from another bank goes sour.

Guarantees are particularly prone to fraud. If a crook gets bank A to guarantee a loan to their business from bank B, then bank B supervises the account while bank A's money is at risk. They can take their time plundering the loan account, and the alarm is only raised when they default and bank B asks bank A for the money. You do not want a single manager able to issue such an instrument.

**Functional separation**: several people act on one transaction in complementary ways. Corporate purchasing is the textbook case — the line manager decides, purchasing raises the order, the store clerk records arrival, accounts matches invoice to order and goods-received note, the accounts manager signs the cheque.

It does not stop there. The line manager gets a debit on their monthly statement, their boss reviews the accounts against profit targets, internal audit can descend at any time, external auditors check a random sample of departments annually, and when fraud is discovered the lawyers pursue the money.

## Prevent, detect, recover

The reliance placed on each leg depends on the application.

- **Prevention-heavy** where detection is delayed and recovery is hard. Corrupt bank guarantees are the case: put extra effort into dual control.
- **Detection-heavy** where prevention is hard. Cashiers can always take cash, so you count the money every day before they go home, and recovery is vigorous enough to deter.

Be explicit about which leg each control serves. A control that is neither preventing, detecting nor enabling recovery is decoration.

## Why dual control on engineers is hard

You may want more than one engineer to approve code going onto a live system. Doing it thoroughly runs into six problems:

1. Many interfaces provide single points of failure.
2. Split-responsibility systems administration is tedious. With care it can be made auditable.
3. Dual control often requires persistent state, which is in tension with programmers' wish to keep transactions atomic. Managing that state means some trusted sysadmins need full access to do their jobs.
4. Moving to DevOps and then DevSecOps may end up with *more* trusted staff. At the very least, the location of trust shifts — more of it moves to the code-review phase.
5. There are emergencies. The ATM system goes down at the weekend and the on-call engineer gets access from home to fix it. Log such accesses and have auditors examine the logs.
6. Your top engineers will inevitably be far more knowledgeable than your auditors, so they could do bad things if they really wanted to.

So there are always engineers who could commit fraud. A sysadmin might create two shadow users who between them authorise a large payment; a payment-system maintainer might pop an extra payment into the queue. Where they get caught is when the balancing controls raise the alarm after a day or two, and the receiving bank's money-laundering controls stop them getting away with much.

**The take-home:** functional controls along prevent–detect–recover are often more important than shared control, because they separate know-how as well as access. But they must be engineered into the application, which makes them proprietary, obscure and less well tested than operating-system mechanisms — and there are limits to how much know-how can be separated. Some people have to understand it all.

At a real bank you might find thirty or forty people you just have to trust: the CEO, the chief dealer, the top sysadmins and others. Know who they are, minimise their number, pay them well, and watch them discreetly.

## Dual control is fragile at organisational interfaces

Banks in California started ignoring the requirement that cheques carry two signatures after installing new processing equipment. Some organisations will not show competitors who is trusted to sign and for how much. And dispute resolution is hard: "my two managers say the money was sent" against "my two say it wasn't".

## Insider fraud patterns

Historically, banks in the English-speaking world sacked about 1% of staff each year, typically for minor embezzlement of a few thousand dollars. No one found an effective way to predict which staff would go bad; previously loyal staff can be thrown off the rails by shocks such as divorce, or by a new manager they cannot stand.

Automation has changed the shape: incidents are rarer and larger.

- **Suborning staff who can see targets.** A gangster subverted two bank staff who spotted target companies — medium-sized firms with over £1m in their accounts. He then phoned the business owner claiming to be from the bank, "authenticated" himself by reading out a couple of recent transactions, and asked them to authenticate themselves by computing a code on their second-factor device. He had already logged in as them and set up a batch of five-figure payments; the code released the batch. Over £113m stolen, £47m recovered.
- **Weak-role placement.** A password-reset clerk conspired to change the password a large corporate used to access its bank account, and over $20m was transferred offshore and never recovered. He had been placed in password reset after failing internal exams.
- **Owning two clerks' PCs instead of suborning two clerks.** Spear-phish accounts staff at a medium-sized firm, take over two staff accounts, and make many four-figure payments before the company notices. In the US, companies that do not notice a fraudulent payment the following day usually have no redress. A typical attack might net half a million.

The defensive lessons are unglamorous: randomise customer allocation so staff cannot collude with a friend; forbid phones, pens and paper in call centres so data cannot leak at scale; require staff to walk customers through security questions before accessing records.

## Culture and the compliance budget

Controls work best where roles are complementary parts of the existing business process, and they exist in a cultural context. Swiss banks require two managers' signatures on almost everything; Americans are much more relaxed. In most countries' banks, staff are moved randomly between tasks and forced to take a one- or two-week holiday with no computer or building access at least once a year. That would be unacceptable in a university — but there is less to steal.

Designing internal controls is highly interdisciplinary. Financial controllers, personnel, lawyers, auditors and systems people all come at it from different directions, offer partial solutions, fail to understand each other's objectives, and things fall down the hole in the middle. Human factors are often neglected, and systems end up vulnerable when helpful subordinates or authoritarian managers circumvent the control to get work done.

Staff have a limited compliance budget. Controls that become rituals get practised for years after their purpose has been forgotten. A culture of limited trust of close colleagues is particularly hard to sustain — another reason functional controls split across business units may be more effective.

## Finding the weak spots

Audit the paths nobody thinks of: address and contact changes, statement and notification addresses, password and recovery changes, limits and thresholds, fee waivers, manual journal entries, corrections and reversals, backdating, and any path where one person can complete a transaction end to end.
