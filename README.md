# Weekend Reading: P vs NP: What It Is and Why It Matters

*İnanç Arın · 29 November 2026*

Reading time: about 20–25 minutes.

P vs NP asks a simple question: if a solution to a problem is easy to check, is it also easy to find? Nobody knows the answer. It is one of the Clay Mathematics Institute's seven Millennium Prize Problems, with a prize of USD 1,000,000 for a correct proof either way.

This autumn there has been a lot of talk about AI systems proving results in mathematics and setting new records in breaking encryption keys. Many posts on social media mix these stories up with P vs NP. By the end of this note you should know what P and NP mean, why the question matters for online security, and what the recent headlines do and do not show.

## 1. Solving versus checking

Some problems are easy to solve from scratch. Others seem slow to solve but are quick to verify once someone hands you an answer. P vs NP is about the gap between the two. The four examples below show the difference with real numbers.

### Example 1: the phone book (both directions are easy)

Suppose a phone book lists 1,000,000 people in alphabetical order by surname.

- **Name to number.** To find "Selin Yılmaz", open the book in the middle. If the names there come after "Yılmaz", ignore the second half; otherwise ignore the first half. Each step halves what is left: 1,000,000, then 500,000, then 250,000, and so on. After about 20 steps a single entry remains, because 2^20 is about a million. This is binary search.
- **Number to name.** Now you are given the number 0532 XXX XX XX and want the name. The book is not sorted by number, so you must check the entries one by one, up to 1,000,000 of them.

The second task is slower, but both are easy in the sense that matters here. If the book doubles to 2,000,000 names, binary search needs one more step and the scan needs twice as many. Work that grows this gently is called polynomial (Section 3), so both directions are in P. The next three examples behave very differently.

### Example 2: Sudoku (checking is easy, solving is not)

- **Checking.** A filled 9 × 9 grid is correct if each of the 9 rows, 9 columns and 9 boxes contains every digit once, and the digits printed in the original puzzle are still in place. That is 27 groups of 9 cells, or 243 cell checks, plus at most 81 more to compare with the original puzzle. For a 100 × 100 grid it is 300 groups of 100 cells, or 30,000 checks: still a fraction of a second.
- **Solving.** A typical 9 × 9 puzzle has about 50 empty cells. Trying every way to fill them with the digits 1 to 9 means up to 9^50, about 5 × 10^47, combinations. Real solvers skip most of these, and 9 × 9 puzzles are easy for a computer in practice. But as the grid grows, no known method is guaranteed to finish quickly on every puzzle.

### Example 3: study partners versus project teams

Take a class of 30 students and a list saying which pairs of students get along.

- **Teams of two.** There are about 6.2 × 10^15 ways to split 30 students into 15 pairs, far too many to try one by one. Yet a clever algorithm, published by Jack Edmonds in 1965, finds a compatible pairing (if one exists) in polynomial time. In the same paper Edmonds argued that polynomial running time is a good definition of "efficient".
- **Teams of three.** There are about 1.2 × 10^18 ways to split the class into 10 teams of three, and now all three members of each team must get along. No polynomial-time algorithm is known for this version.
- **Checking** a proposed plan is easy in both cases. For teams of three, you look at 10 teams and check 3 pairs in each: 30 lookups.

*Where do these numbers come from?* Take the first student on the list: there are 29 possible partners. Set that pair aside and take the next unpaired student: 27 possible partners remain. Then 25, then 23, and so on down to 1. The total is 29 × 27 × 25 × … × 3 × 1 = 6,190,283,353,629,375, or about 6.2 × 10^15. For teams of three the idea is the same: the first student chooses 2 teammates from the other 29 (406 ways), the next unassigned student chooses 2 from the remaining 26 (325 ways), and so on, giving about 1.2 × 10^18. You can check both in Python:

```python
import math

pairs = math.factorial(30) // (2**15 * math.factorial(15))
triples = math.factorial(30) // (6**10 * math.factorial(10))

print(pairs)    # 6190283353629375, about 6.2 x 10^15
print(triples)  # 1208883745669600000, about 1.2 x 10^18
```

This example shows that a huge number of possibilities does not by itself make a problem hard. What matters is whether a clever shortcut exists. Pairs have one; nobody has found one for triples.

### Example 4: multiplying versus factoring

- **Multiplying.** 101 × 103 = 10,403 takes a moment by hand. A computer multiplies numbers with hundreds of digits in microseconds.
- **Factoring.** Given 10,403, find the two primes. The simplest method is to try dividing by 2, 3, 5, 7 and so on, up to the square root (about 101). That works for small numbers. For a 600-digit number the square root has about 300 digits, so this method would need more than 10^290 divisions. Much better methods exist, but none is known to run in polynomial time on ordinary computers.
- **Checking** a claimed answer takes a single multiplication.

Online security is built on this last asymmetry. Section 5 shows how.

## 2. The same gap in Python

Here is a concrete version, related to the classic Subset Sum problem. You have a voucher worth 100,000,000 points that you must spend exactly, and the store requires you to buy exactly 3 items from a catalog of n items. Is there a combination that hits the target?

Checking a friend's suggestion and searching for an answer yourself look like this:

```python
# Checking a proposed answer: a few steps.
def check_three_items(chosen_prices, target):
    if len(chosen_prices) != 3:
        return False

    total = 0
    for price in chosen_prices:
        total = total + price

    return total == target


# Searching by brute force: try every trio of items, roughly n^3 steps.
def find_three_items(prices, target):
    n = len(prices)

    for i in range(n):
        for j in range(i + 1, n):
            for k in range(j + 1, n):
                candidate = [prices[i], prices[j], prices[k]]
                if check_three_items(candidate, target):
                    return candidate

    return None
```

Now change one rule: you may buy any number of items (1, 7, 30, and so on) as long as the total hits a large target exactly.

- Checking is still fast. A basket of 50 items takes one loop of 50 additions.
- Searching is not. Three nested loops are no longer enough. Each item is either in the basket or not, so there are 2^n possible baskets: 1,024 for 10 items, and about 1.13 × 10^15 for 50 items.

![Allowing any number of items makes the count explode: possible baskets on an ordinary scale and on a log scale](images/baskets-growth.png)

*Computed: C(n, 3) = n(n − 1)(n − 2) / 6 and 2^n, for n = 10 to 60.*

With exactly 3 items there are only C(50, 3) = 19,600 baskets: 50 × 49 × 48 ordered choices, divided by 6 because the order of the items does not matter. That count grows like n^3, which is polynomial. Allowing any number of items is what turns it into 2^n.

A note for those who know dynamic programming: if the prices and the target are small integers, say up to 100, dynamic programming solves Subset Sum quickly. When the numbers have many digits, its table becomes far too large.

No one knows an algorithm for Subset Sum that is fast for every input with many-digit numbers. No one has proved that such an algorithm cannot exist, either.

## 3. What P and NP are

Computer scientists classify yes/no questions, such as "Is there a basket that adds up to the target?", by how the number of steps grows with the input size n.

- **P (polynomial time):** problems a computer can solve in a number of steps bounded by n, n^2, n^3 or some other fixed power n^k. Searching a list (n steps), sorting (about n log n), finding shortest routes on a map, and the three-item search above (about n^3) are all in P.
- **NP (nondeterministic polynomial time):** problems where every "yes" answer comes with a hint, also called a certificate, that lets you check the answer in polynomial time. A filled Sudoku grid or a list of chosen items is such a hint.

Two points are often misunderstood. First, NP does not mean "not polynomial". The N stands for nondeterministic: an imaginary machine that guesses the right hint and then checks it in polynomial time. Second, every problem in P is also in NP. If you can solve a problem quickly, you can check a "yes" answer by solving it yourself and ignoring the hint. So P is contained in NP.

![P sits inside NP; the NP-complete problems are the hardest part of NP](images/p-np-diagram.png)

*P, NP and NP-complete, assuming P ≠ NP · examples from this note.*

- If P = NP, every problem whose solutions are easy to check also has a fast algorithm; we just have not found it yet.
- If P ≠ NP, some problems in NP are genuinely harder to solve than to check.

### Why polynomial time matters

The table assumes a computer that performs one billion (10^9) steps per second.

| n | n^2 steps | n^3 steps | 2^n steps | Time for 2^n steps |
| --- | --- | --- | --- | --- |
| 10 | 100 | 1,000 | 1,024 | about 1 microsecond |
| 20 | 400 | 8,000 | about 1 million | about 1 millisecond |
| 50 | 2,500 | 125,000 | about 1.13 × 10^15 | about 13 days |
| 100 | 10,000 | 1,000,000 | about 1.27 × 10^30 | about 40 trillion years |

The universe is about 13.8 billion years old, so the last entry is roughly 2,900 times its age. At n = 100, the n^3 column still takes only a millisecond.

### What it means for a problem to be hard

You may wonder: if my computer solves a Sudoku in a second, how can Sudoku be a hard problem? Complexity theory asks how an algorithm behaves on the *worst* inputs as they grow. Many particular puzzles, even large ones, are easy to solve. Calling a problem hard does not mean every instance is difficult. It means nobody knows an algorithm that is guaranteed to solve *every* instance in polynomial time.

## 4. NP-complete problems

This section rests on one idea you have probably used already: turning a new problem into one you already know how to solve. You already know the first half of this idea from IF 100 as **abstraction**: ignoring the details that do not matter and keeping only the structure of the problem. A reduction adds a second step: recognize that the structure left over is a problem you already know, and reuse its solution.

### Translating one problem into another

Draw a dot for each of the 81 cells of a Sudoku. Connect two dots with a line if their cells are in the same row, the same column or the same 3 × 3 box. Now think of the digits 1 to 9 as 9 colors. A correct Sudoku is exactly a way of coloring the dots so that no two connected dots get the same color. The digits already printed in the puzzle are dots whose colors are fixed in advance.

![A Sudoku is a graph-coloring problem in disguise](images/sudoku-graph.png)

*A 4 × 4 Sudoku and its graph · a 9 × 9 Sudoku works the same way, with 81 dots and 20 lines from each dot.*

So a program that colors such dot-and-line pictures (graphs) can also solve Sudoku. Translate the puzzle into dots and lines, run the coloring program, and read the colors back as digits. The translation itself is quick: 81 dots and a few hundred lines. A quick translation like this is called a **reduction**.

The consequence is what matters: if graph coloring had a fast algorithm, Sudoku would have one too. In this sense, coloring is at least as hard as Sudoku.

### The hardest problems in NP

A few special problems in NP work like a universal target: pick *any* problem in NP, and it can be quickly translated into each of them. These are called **NP-complete**. A fast algorithm for any single NP-complete problem would, through these translations, give a fast algorithm for every problem in NP, and so prove P = NP.

It is not obvious that such problems exist at all. In 1971 Stephen Cook, and independently Leonid Levin, proved that one does: SAT, a puzzle about True/False values, explained just after the list below. A year later Richard Karp showed 21 more. Today thousands are known, and several have already appeared in this note:

- Sudoku on large grids (n² × n² instead of 9 × 9)
- Subset Sum, from Section 2
- Splitting a class into teams of three where everyone gets along, from Section 1
- Coloring a map with 3 colors so that neighboring countries differ
- Deciding whether a delivery route through all the cities can be shorter than a given length

**What SAT asks.** You know Boolean expressions from Python. Take three variables `x`, `y` and `z` and this condition:

```python
(x or y) and (not x or z) and (not y or not z)
```

SAT asks: can you set each variable to `True` or `False` so that the whole condition comes out `True`? Here you can. With `x = True`, `y = False` and `z = True`, each bracket is `True`, so the whole condition is `True`. Checking a proposed assignment is easy: plug the values in and evaluate, which Python does instantly. Finding one is the hard part. With n variables there are 2^n possible assignments, and for large formulas no known method is fast on every input.

They look completely different, but in a precise sense they are the same problem: each can be translated into any other. Nobody has found a fast algorithm for any of them. Because they all stand or fall together, this long shared failure is the main reason most experts believe P ≠ NP.

### Not every hard problem is NP-complete

Factoring is in NP, since checking p × q = n takes one multiplication. But most experts believe factoring is not NP-complete: it seems to sit somewhere between the easy problems and the hardest ones. A fast factoring algorithm would therefore break RSA without settling P vs NP.

## 5. Why it matters

1. **Cryptography.** Online security relies on tasks that are easy in one direction and hard in the other. Multiplying two large primes is fast; recovering them from their product has no known fast method on ordinary computers, and RSA relies on this (see the example below). Since a proposed secret key is easy to check, breaking such a scheme is an NP-type search problem. If P = NP, every scheme whose security rests on a hard computational problem, including the newer post-quantum schemes, could in principle be broken efficiently. This is why P vs NP attracts so much curiosity, excitement and, at times, worry: a proof either way would be a landmark in mathematics, and a proof of P = NP that came with a practical algorithm would force the world to rethink how it keeps data safe.
2. **Optimization.** Scheduling university exams, routing delivery trucks, laying out computer chips and packing containers all lead to NP-complete problems. In practice, engineers use heuristics that work well on typical cases but come with no guarantee.
3. **Mathematics.** Checking a formal, step-by-step proof is mechanical and fast; finding one takes creativity. If P = NP, finding proofs of reasonable length would, in principle, be about as easy as checking them.

### Public key and private key: the padlock picture

Suppose Ayşe wants anyone to be able to send her secret messages, including people she has never met, over a network that anyone can watch. Public-key encryption solves this with two different keys.

![Anyone can lock with the public key; only the private key unlocks](images/padlock.png)

*Public and private keys as padlocks and a key.*

1. Ayşe has many identical padlocks that only her own key opens. She hands out open padlocks to anyone who asks and keeps the single key to herself. The open padlock is her **public key**; the key is her **private key**.
2. Mehmet puts his message in a box and snaps one of Ayşe's padlocks shut.
3. He sends the box over the internet. Anyone can see the box, and anyone can get a padlock of their own, but being able to close a padlock does not help you open one.
4. Only Ayşe's private key opens the box.

So the public key is for locking and can be shared with the whole world; the private key is for unlocking and never leaves its owner. Ayşe and Mehmet never had to meet to agree on a secret in advance. That is why this idea is used whenever your browser sets up a secure https:// connection.

In RSA, the padlock and the key are made of numbers. The public key is a pair of numbers (n, e), and the private key is a single number d. Locking with the public key is easy, but undoing the lock needs d. Working out d from the public key is as hard as factoring n, and factoring n is the best-known way to break RSA. (Strictly speaking, nobody has proved that every possible attack on RSA must factor n, but no other general attack is known.) The example below shows this with small numbers.

### A small example: how RSA uses factoring

RSA lets anyone lock a message with a public key, while only the owner of the matching private key can open it. Here it is with toy numbers; real keys use primes with about 300 digits.

1. Choose two primes, p = 5 and q = 11, and multiply them: n = 55.
2. Compute φ = (p − 1)(q − 1) = 4 × 10 = 40. This counts the numbers from 1 to n that share no factor with n.
3. Choose a public exponent e that shares no factor with 40, for example e = 3.
4. Find the private exponent d such that e × d leaves remainder 1 when divided by φ. Since 3 × 27 = 81 = 2 × 40 + 1, d = 27.
5. Publish the public key (n, e) = (55, 3). Keep d = 27 secret.

To send the message m = 7, compute 7^3 mod 55. Since 7^3 = 343 = 6 × 55 + 13, the encrypted message is 13. The owner decrypts by computing 13^27 mod 55, which gives 7 again.

![Toy RSA: lock, send, unlock](images/rsa-flow.png)

*Toy RSA: lock, send, unlock · numbers from the example above.*

You can check this in Python:

```python
n, e, d = 55, 3, 27
c = pow(7, e, n)   # encrypt: gives 13
m = pow(c, d, n)   # decrypt: gives 7
print(c, m)
```

Why is this secure? Everyone knows n and e. To find d, an attacker needs φ, and finding φ without knowing p and q is as hard as factoring n. For n = 55 that is instant. For a 617-digit n, as in a standard 2048-bit key, no known method on ordinary computers finishes in any reasonable time.

How this connects to P vs NP:

- Checking a proposed factorization takes one multiplication, so factoring is in NP. If P = NP, factoring would be in P, and RSA could in principle be broken.
- The reverse does not hold. Factoring is not believed to be NP-complete, so it could turn out to be easy even if P ≠ NP. On a large quantum computer, Shor's algorithm already factors quickly. This is why the newer post-quantum schemes are built on different problems.

And if P ≠ NP? Then some problems really are beyond efficient computation. This would still not prove that RSA is safe: factoring could turn out to be in P even if the NP-complete problems are not.

### Two caveats

1. Polynomial does not mean fast in practice. An algorithm that takes n^100 or n^1000 steps would prove P = NP but would be useless on a real computer.
2. A proof need not come with an algorithm. Someone could prove that a polynomial-time algorithm exists without showing how to build it.

## 6. The autumn 2026 news

None of this autumn's results settles P vs NP, and there is no accepted proof either way. Two separate stories are behind the headlines.

### The Exponential Time Hypothesis (October 2026)

In 1999 Russell Impagliazzo and Ramamohan Paturi proposed the Exponential Time Hypothesis (ETH), a much stronger claim than P ≠ NP. ETH says that 3-SAT needs truly exponential time, roughly 2^(c·n) steps for some constant c > 0.

On 26 October 2026, [OpenAI](https://github.com/openai/math/tree/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026) published a claimed disproof of ETH together with a machine-checked proof in the Lean proof assistant. [Anthropic](https://letsdatascience.com/blog/ai-proof-exponential-time-hypothesis-how-to-check) published its own proof of the same result on the same day.

- **What is claimed:** an algorithm for 3-SAT that takes roughly 2^(n / √(log n)) steps, which grows slightly more slowly than 2^(c·n) for every fixed c > 0.
- **Why this is not P = NP:** a slightly sub-exponential running time is still very far from polynomial. For comparison, brute force takes 2^n steps, the best previously known algorithms about 1.3^n, the new claim about 2^(n / √(log n)), while P = NP would require n^k.
- **Status:** Impagliazzo, Paturi and Ryan Williams (MIT) are leading the review and have said their involvement is not a guarantee that the claim is correct. The speedup only matters for astronomically large inputs, so the algorithm is not practical and has no effect on encryption.

![The ETH claim moves 3-SAT just below exponential, still far from polynomial](images/complexity-ladder.png)

*Running times for 3-SAT · schematic, not to scale.*

### Factoring records for older RSA keys (September to November 2026)

- In September 2026, engineers working with AI coding agents built number field sieve software for GPUs and factored [RSA-260](https://postquantum.com/security-pqc/sa-260-factored-gpu-devin/) (862 bits) and then [RSA-896](https://officechai.com/ai/claude-helped-factor-rsa-896-a-270-digit-encryption-challenge-says-anthropic-engineer/).
- In November 2026, [Google DeepMind](https://letsdatascience.com/news/google-deepmind-ai-agents-find-faster-attacks-on-legacy-rsa-5d679013) reported AI-found improvements to attacks on older 1024-bit RSA keys.
- These are engineering improvements to known methods, mainly the number field sieve, not polynomial-time algorithms. Standard 2048-bit RSA keys are not affected, and factoring is not believed to be NP-complete anyway.

Complexity theorist Lance Fortnow [wrote in June 2026](https://blog.computationalcomplexity.org/2026/06/respect-p-v-np-problem.html) that he does not expect P vs NP to be solved in his lifetime, by humans or by machines. Treat posts claiming "P = NP solved" with skepticism.

## 7. Common misconceptions

The claims on the left come up often in popular posts. You can use this table to check what you read.

| Claim you may read | What is actually true |
| --- | --- |
| "NP means not polynomial." | NP means nondeterministic polynomial time: proposed answers can be checked quickly. |
| "P problems are easy; NP problems are the hard ones." | Every P problem is also in NP. The hardest problems in NP are the NP-complete ones (assuming P ≠ NP). |
| "Reverse phone-book lookup is NP-hard." | Scanning an unsorted list of n items takes at most n steps, which is linear time and in P. |
| "Factoring is NP-complete" or "Factoring is not in NP." | Factoring is in NP, and most experts believe it is not NP-complete. |
| "Breaking RSA means testing every prime up to n." | Real attacks use the number field sieve, which is much faster than brute force but still not polynomial. |
| "Quantum computers solve NP-complete problems." | Shor's algorithm factors quickly on a large quantum computer, but quantum computers are not expected to solve NP-complete problems efficiently. |
| "Beating 2^(c·n) proves P = NP." | There is a vast gap between polynomial (n^k) and exponential (2^n); 2^(n / √(log n)) lies inside that gap. |
| "If P = NP, all encryption breaks tomorrow." | The algorithm might take n^100 steps, or the proof might not give an algorithm at all. |

## Optional questions for the curious

1. Write a Python function with basic `for` loops that checks whether one row of a 9 × 9 Sudoku contains the digits 1 to 9 without repeats. Roughly how many steps does checking a full 9 × 9 grid take? How does that scale for a 100 × 100 grid?
2. Explain in one sentence why every problem in P is also in NP.
3. Copy `find_three_items` from Section 2 and run it on lists of 100, 200 and 400 random positive numbers, with `target = -1` so that no trio matches and every one is tested. How does the running time change each time you double n? Compare this with what would happen for 2^n.
4. Suppose someone finds a proven n^1000 algorithm for 3-SAT tomorrow. Would anything change on your laptop the next day? Would anything change in theoretical computer science?

## Further reading

- Siobhan Roberts, ["The 50-year-old problem that eludes theoretical computer science"](https://www.technologyreview.com/2021/10/27/1037123/p-np-theoretical-computer-science/), MIT Technology Review, 2021. A readable account of the problem and the people who have worked on it.
- Lance Fortnow, *The Golden Ticket: P, NP, and the Search for the Impossible*, Princeton University Press, 2013. Chapters 1 and 2 need no technical background.
- Lance Fortnow, ["Respect the P v NP Problem"](https://blog.computationalcomplexity.org/2026/06/respect-p-v-np-problem.html), Computational Complexity blog, June 2026. An expert's view on AI and P vs NP.
- XenoSpectrum, [article on OpenAI's ETH claim](https://xenospectrum.com/en/openai-exponential-time-hypothesis-false-claim/), October 2026. A careful account of what the claim does and does not show.
- Clay Mathematics Institute, [P vs NP](https://www.claymath.org/millennium/p-vs-np/), the official Millennium Prize page for the problem.

---

© 2026 İnanç Arın. This work is licensed under a [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, as long as you give appropriate credit.
