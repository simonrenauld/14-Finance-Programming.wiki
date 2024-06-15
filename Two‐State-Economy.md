conomy:
An economy is an abstract concept encompassing various elements like assets (real, financial), agents (individuals, institutions), and money. It simplifies discussions by summarizing these components.

Real Assets:
Real assets in an economy range from simple items like chicken eggs to complex machinery. Ownership and production details are initially irrelevant.

Agents:
Agents are active participants in the economy, involved in producing, consuming, or trading assets. They include individuals and institutions like banks.

Time:
Economic activities, such as trading, occur at specific points in time. For simplicity, we consider two time points: 
𝑡
=
0
t=0 (today) and 
𝑡
=
1
t=1 (one year from today).

Money:
Money is available in unlimited supply and is infinitely divisible. It serves as a numeraire, standardizing the value of all goods. Prices are expressed as fractions or multiples of currency units.

Cash Flow:
Cash flows combine time and currency. For example, an investment might require 9.5 currency units today and pay back 11.75 after a year. Cash flows can be positive (inflows) or negative (outflows).

Return:
Return is the sum of cash flows from an investment, while the rate of return is this sum divided by the initial investment.

Interest:
Interest is earned on deposited currency units or paid on borrowed ones. It's the price for controlling money that belongs to another agent.

Present Value:
Present value compares future cash flows to today's value, discounting them using the fixed interest rate in the economy.

Net Present Value:
Net present value (NPV) is the sum of today’s cash outflow and the present value of future cash inflows. Positive NPV suggests proceeding with the investment, while negative NPV advises against it.

Uncertainty:
Future cash inflows are uncertain and depend on the economy's state (e.g., good or bad). These states influence the cash flows of investment projects.

Risk and Probability:
Risk involves probabilities of different economic states occurring. Probabilities for these states form a probability measure, creating a model of an economy under risk.

Python Implementation:
Python can model these concepts using data types like int for integers and float for real numbers. Functions can calculate returns, present values, and NPVs, while packages like NumPy handle vectors and matrices for complex financial modeling.

Expectation
In probability theory, the expectation (or expected value) of a random variable is the long-run average value it takes after many repetitions of an experiment. For a discrete random variable 
𝑆
1
S 
1
​
  with possible outcomes 
𝑆
1
,
𝑢
S 
1,u
​
  and 
𝑆
1
,
𝑑
S 
1,d
​
 , and probabilities 
𝑝
p and 
1
−
𝑝
1−p respectively, the expectation 
𝐸
[
𝑆
1
]
E[S 
1
​
 ] is calculated as:

𝐸
[
𝑆
1
]
=
𝑝
⋅
𝑆
1
,
𝑢
+
(
1
−
𝑝
)
⋅
𝑆
1
,
𝑑
E[S 
1
​
 ]=p⋅S 
1,u
​
 +(1−p)⋅S 
1,d
​
 

Example Calculation
Given:

𝑆
1
,
𝑢
=
20
S 
1,u
​
 =20
𝑆
1
,
𝑑
=
5
S 
1,d
​
 =5
𝑝
=
0.4
p=0.4
The expectation is:

𝐸
[
𝑆
1
]
=
0.4
⋅
20
+
0.6
⋅
5
=
8
+
3
=
11
E[S 
1
​
 ]=0.4⋅20+0.6⋅5=8+3=11

Dot Product Interpretation
The expectation can also be seen as the dot product of two vectors:

Probability vector: 
𝑃
=
(
𝑝
1
−
𝑝
)
P=( 
p
1−p
​
 )
Price vector: 
𝑆
1
=
(
𝑆
1
,
𝑢
𝑆
1
,
𝑑
)
S 
1
​
 =( 
S 
1,u
​
 
S 
1,d
​
 
​
 )
So,

𝐸
[
𝑆
1
]
=
𝑃
⋅
𝑆
1
=
𝑝
⋅
𝑆
1
,
𝑢
+
(
1
−
𝑝
)
⋅
𝑆
1
,
𝑑
E[S 
1
​
 ]=P⋅S 
1
​
 =p⋅S 
1,u
​
 +(1−p)⋅S 
1,d
​
 

Python Implementation
Using NumPy: