# Micro Sprint 4

## 1. Description of the problem and the proposed solution

### Problem Description

University students often struggle to maintain clear and consistent control over their personal finances due to low awareness of daily spending, forgotten expense tracking, and limited motivation to budget over time. Although many students attempt to manage their money using manual tools or basic finance apps, these approaches introduce friction, require constant effort, and fail to adapt to real-life behaviors. As a result, small recurring expenses go unnoticed, financial decisions become reactive, and budgeting is perceived as stressful or restrictive rather than supportive.

### Proposed Solution Description

We propose a mobile finance application designed specifically for university students that reduces friction in expense tracking and promotes healthier financial habits through automation, data-driven insights, and behavioral support. The application combines automatic expense registration, receipt processing, budgeting tools, and personalized feedback to help users gain visibility and control over their finances without increasing cognitive load. By adapting to different financial behaviors and emphasizing clarity over restriction, the solution transforms financial management into an accessible and empowering daily practice.

## 2. Analytics Persona

<img width="813" height="763" alt="Analytics Persona drawio" src="https://github.com/ISIS3510-202610-Team21/Wiki/blob/main/Images/Analytics%20Persona.png" />

[Open in other tab](https://github.com/ISIS3510-202610-Team21/Wiki/blob/main/Images/Analytics%20Persona.png)

## 3. Problems-Alternative-Solutions (PAS)
### PAS 1 – Inefficiency of Manual Expense Logging

**Problem**<br>
Manually logging expenses is boring and time-consuming.

**Alternatives**<br>  
Students manually enter expenses in finance apps, take notes, or rely on memory to recall purchases at the end of the day or week. In many cases, receipts are kept temporarily or discarded, and expense tracking is postponed.

**Solution**<br> 
The app automatically records expenses from bank transactions, scans physical receipts, and extracts expense data from PDF invoices, significantly reducing the need for manual input.

### PAS 2 – Lack of Visibility of Small Recurring Expenses

**Problem**<br>  
Small recurring expenses negatively impact the budget without being immediately noticeable.

**Alternatives**<br>   
Students review bank statements occasionally or rely on monthly summaries provided by their banks. Some notice the issue only when money runs out, without understanding which small expenses contributed the most.

**Solution**<br>
The application identifies, categorizes, and aggregates small recurring expenses, presenting their cumulative impact clearly through visual summaries. This enables users to recognize spending patterns and take informed financial decisions.

### PAS 3 – Poor Awareness of Available Spendable Money

**Problem**<br>  
Students struggle to understand how much money they can actually spend after accounting for fixed expenses, savings goals, and upcoming commitments.

**Alternatives**<br>   
Students check their bank balance and mentally estimate what they can spend. Some use spreadsheets or notes to track obligations, but these approaches are manual, fragmented, and quickly become outdated.

**Solution**<br>  
The app calculates and displays a real-time “safe-to-spend” amount by subtracting fixed expenses, planned payments, and savings goals from the total balance. This value updates dynamically as new expenses are registered.

### PAS 4 – Low Motivation to Maintain Budgeting Habits Over Time

**Problem**<br>  
Students lose motivation to budget consistently because budgeting feels restrictive, repetitive, and disconnected from their personal goals.

**Alternatives**<br>   
Students start budgeting with enthusiasm but abandon it after a few weeks. Others only review expenses reactively when money is almost gone, relying on self-control instead of structured support.

**Solution**<br>   
The app reframes budgeting as a motivating process by linking budgets to personal goals, visual progress indicators, and positive feedback. This encourages sustained engagement and helps users perceive budgeting as empowering rather than limiting.

### PAS 5 – Fragmented Financial Information Across Multiple Sources

**Problem**<br>  
Students manage their finances across multiple accounts and payment methods (debit cards, credit cards, digital wallets, cash), which leads to fragmented financial information and an incomplete understanding of their overall financial situation.

**Alternatives**<br> 
Students switch between banking apps, digital wallets, and manual notes to check balances and transactions. Some focus only on their main bank account and ignore secondary spending sources, resulting in blind spots and inaccurate budgeting.

**Solution**<br>
The application consolidates financial data from multiple accounts and payment methods into a single unified dashboard. By centralizing transactions and balances, the app provides a holistic and accurate view of the user’s finances, enabling better planning and more informed decisions.

### PAS 6 – Delayed Feedback on Financial Decisions

**Problem**<br>  
Students receive feedback about their financial decisions too late, often only realizing the consequences after overspending has already occurred.

**Alternatives**<br> 
Students notice financial issues when their balance becomes low or when monthly statements arrive. At that point, corrective actions are limited, and the learning opportunity is largely lost.

**Solution**<br>
The app delivers timely, contextual feedback at the moment financial decisions are made. Through smart notifications and predictive insights, users are warned when spending patterns deviate from their goals, allowing them to adjust behavior proactively rather than reactively.

### PAS 7 – Difficulty Distinguishing Academic vs. Personal Expenses

**Problem**<br> 
Students often mix funds intended for photocopies, lab materials, or textbooks with their leisure budget, leading to a shortage of essential academic funds by the end of the semester.

**Alternatives**<br> 
Students try to separate money into different accounts or use physical envelopes. Others simply hope their card balance covers everything without knowing exactly how much they have invested in their degree versus how much they have spent on outings.

**Solution**<br>
The application implements an intelligent tagging system that automatically separates academic expenses from personal ones. By detecting transactions at bookstores, stationary shops, or university platforms, the app assigns them to the "Academic Budget," allowing users to see exactly what remains available for their studies.

### PAS 8 – Inability to Predict Cash Flow During High-Spending Seasons

**Problem**<br> 
There are specific months (such as the start of a semester or midterm weeks) where expenses increase drastically, and students fail to anticipate how much extra money they will need.

**Alternatives**<br> 
Students rely on their memory of what they spent the previous year or borrow money at the last minute when tuition or expensive material costs arrive. They lack a projected view of their future financial situation.

**Solution**<br> 
The application uses historical data analysis to generate a "Financial Seasonality Calendar." The system identifies high-spending months based on past behavior and alerts the user weeks in advance, suggesting a prior savings plan to cover those spending peaks without stress.

### PAS 9 - The Cycle of Lump-Sum Income

**Problem**<br> 
Students often receive their funding (scholarships, student loans, or parental allowances) in large, infrequent lump sums at the start of the semester. This creates a false sense of wealth followed by a desperate lack of funds in the final months of the term.

**Alternatives**<br> 
Students attempt to mentally ration the money or leave it in a savings account, transferring arbitrary amounts when they feel they need it. Without an actual structured payout system, many justify buying unnecessary luxuries early in the semester assuming the large balance will last longer than it actually does.

**Solution**<br> 
The application "holds" the lump sum and releases a fixed, automated "weekly paycheck" into the user’s spendable account. By converting a semester's worth of capital into a steady, simulated salary, the app prevents early-semester splurging and ensures the student has consistent funds available during finals week.

### PAS 10 – Social Expense Leakage and Informal Debts

**Problem**<br> 
A significant portion of university spending involves shared costs—Ubers, group dinners or materials for group projects where tracking "who owes whom" is socially awkward, and often leads to lost money.

**Alternatives**<br> 
Students rely on mental notes, group chats, or simply "eating the cost" to avoid the discomfort of asking a friend to repay a small amount like $5.000. They often settle for an informal "you get the next one" system, which is rarely mathematically accurate and results in the organized student subsidizing the forgetful ones.

**Solution**<br> 
Solution The application integrates a "Social Ledger" that allows users to instantly split specific transactions from their bank feed with contacts. It tracks net balances and sends polite, automated settlement reminders, removing the social friction of debt collection while ensuring the user recovers their lending.


### PAS 11 – Emotional Spending Triggered by Stress or Social Pressure

**Problem**<br>  
Students frequently make impulsive purchases during moments of stress, social pressure, or emotional fatigue, which later generates regret and financial anxiety.

**Alternatives**<br>  
Students rely on willpower, delete shopping apps temporarily, or promise themselves to “spend less next month.” Some try to mentally justify purchases without analyzing the emotional trigger behind them. These approaches are reactive and inconsistent.

**Solution**<br>  
The application detects unusual spending spikes or category deviations (e.g., higher-than-average spending in food delivery or entertainment) and triggers a contextual reflection prompt before or immediately after the transaction. The app may ask questions like: “Was this purchase planned?” or “Does this align with your monthly goal?”  

By combining behavioral analytics with gentle nudges, the system increases awareness of emotional spending patterns and helps users build healthier financial self-regulation habits.


### PAS 12 – Lack of Long-Term Financial Projection Visibility

**Problem**<br>  
Students struggle to understand how their current spending behavior will affect their financial position in the coming months, leading to short-term decision-making without long-term awareness.

**Alternatives**<br>  
Students check their current balance and assume they are “fine” if money is still available. Some create rough mental projections or informal notes, but these lack dynamic updates and fail to account for variable spending trends.

**Solution**<br>  
The application includes a dynamic financial projection feature that estimates the user’s end-of-month balance and future cash flow based on current spending velocity, fixed expenses, and savings goals.  

By visualizing future outcomes (e.g., “At your current rate, you will exceed your budget in 12 days”), the app transforms abstract financial consequences into clear, actionable insights, enabling proactive decision-making.

## 4. Context Canvas
To clearly illustrate the environment and overall structure of our proposed solution, we developed a Context Canvas for the selected problem. The image is provided in high resolution and can be enlarged for detailed viewing. 
<img width="1000" height="600" alt="canvas (1)" src="https://github.com/ISIS3510-202610-Team21/Wiki/blob/main/Images/Context%20Canvas.png" />

[Open in other tab](https://github.com/ISIS3510-202610-Team21/Wiki/blob/main/Images/Context%20Canvas.png)


Our Context Canvas presents a fully mobile financial management solution designed for students and young adults who struggle with time constraints, impulse spending, shared expenses, and financial anxiety. The app focuses on reducing friction through automatic expense detection, receipt scanning, smart reminders, budgeting tools, shared pools, analytics, and personalized advice — all optimized for smartphone use.

The environment is primarily mobile and fast-paced, where users interact with the app during daily activities such as shopping, splitting bills, or reviewing their budget on the go. The app integrates with banking services, the phone’s camera, notifications, secure storage, and cloud-based backend services for authentication, analytics, OCR processing, and synchronization. Key constraints include strong data encryption, privacy compliance, offline tolerance, low friction UX, and high reliability.

Overall, the solution differentiates itself by combining automation, behavioral nudges, gamified challenges, and social accountability in a fully mobile-first experience focused on habit improvement and emotional relief — not just expense tracking.


## 5. Business questions


### Type 1

**Question #1:**  
What app module crashes more frequently?

**Why this is a Type 1 question:**  
- It focuses on internal app telemetry (crashes and stability).  
- It uses internal performance data collected from the app.  
- The answer is intended for the development team, not the end user.  
- It supports technical decisions related to debugging and optimization.  

**Expected usage of the answer:**  

The development team can identify the module with the highest crash frequency and prioritize fixes, improving overall app stability and performance.
 

### Type 2

**Question #2:**  
For a given user, how many days have passed since their last registered expense?

**Why this is a Type 2 question:**  
- It focuses on the individual user and their interaction with the app.  
- The answer is meant to be presented to the user (e.g., reminders, notifications, warnings).  
- It helps guide the user toward better daily behavior (consistent expense logging).  
- The question avoids subjective terms and is based on measurable data (dates and counts).

**Expected usage of the answer:**  

The app can trigger contextual reminders or warnings when users stop logging expenses for several days, improving tracking consistency and user experience.

**Question #3:**  
For a given user, how frequently do they categorize their expenses incorrectly or leave them uncategorized?

**Why this is a Type 2 question:**  
- It analyzes the user’s behavior when interacting with the expense categorization feature.
- It seeks to diagnose how user actions affect the quality of generated insights.
- It focuses on understanding why monthly summaries may be misleading or incomplete.
- It is based on measurable data (categorization rates, missing categories, error counts).

**Expected usage of the answer:**  

The app can identify users who struggle with categorization and provide targeted guidance, prompts, or smart suggestions to improve the accuracy of expense reports.

**Question #4:**  
Whats the most common time of the day when the user register their expenser?

**Why this is a Type 2 question:** 
- It focuses on a particular user and their individual usage pattern.
- The answer is meant to be shown or used directly in the app to improve their daily interaction.
- It relies on internal behavioral data (timestamps of expense records).
- Its purpose is to adapt the app’s behavior (reminders, nudges, interface timing) to improve the user’s personal experience.

**Expected usage of the answer:**  
The app can send personalized reminders at the user’s most active time to increase consistency in expense tracking.

**Question #5:**  
How many "small recurring expenses" have been registered over the last three months?

**Why this is a Type 2 question:** 
- It focuses on the financial behavior of a specific user.
- The result can be directly presented inside the app to improve daily awareness.
- It uses internal transactional data (expense history and recurrence patterns).
- It helps the user understand patterns that affect their personal financial control.

**Expected usage of the answer:**  
The app can show the user how much these small recurring expenses impact their budget and suggest actions to manage or reduce them.


### Type 3

**Question #6:**  
Which expense registration methods (manual entry, receipt scanning, or automatic transaction import) are used the less per week?

**Why this is a Type 3 question:**  
- The answer directly informs decisions about keeping, improving, or removing features.  
- It is not meant to be shown directly to users, but to guide product and design decisions.  
- It analyzes usage frequency of core functionalities.  
- The output is a list of features, not a yes/no result.

**Expected usage of the answer:**  

Low-usage registration methods can be redesigned, simplified, or deprioritized, allowing the team to focus development effort on the most valuable features. 

**Question #7:** 
Which "Gamification" features (specifically: Streak Counters, Avatar Customization, and Achievement Badges) are used the less per week??

**Why this is a Type 3 question:**  
- The answer helps the business decide whether to "kill" specific gamification features that are cluttering the UI without adding value, or to update them to be more engaging.
- It directly tests the hypothesis that "students want a gamified experience" against actual usage data.
- The output (a specific list of low-engagement features) allows the design team to remove distractions and streamline the interface.

**Expected usage of the answer:** 

If the data shows that users ignore Avatar Customization but engage highly with Streak Counters, the development team can remove the Avatar feature in the next update to reduce app size and complexity.

**Question #8:**  
What is the avarage "Edit Rate" on fields populated by the OCR Receipt Scanner immediately after a scan?

**Why this is a Type 3 question:** 
- It evaluates the performance and acceptance of a specific feature (the OCR Receipt Scanner).
- It measures how users interact with that feature (how often they correct auto-filled fields).
- The result supports product decisions such as improving, redesigning, or removing the feature.
- The answer is not shown directly to users, but used internally to guide UX/UI or functionality changes.

**Expected usage of the answer:**  
If the edit rate is high, the team may improve the OCR accuracy or redesign the scanning interface. If it is low, it validates that the feature works properly and should be maintained or expanded.

### Type 4

**Question #9:**  
Which specific fast-food chains or coffee shops (e.g., Tostao, Dunkin, Subway) have the highest transaction frequency between 11:00 AM and 2:00 PM within a 1 km radius of major university campuses?

**Why this is a Type 4 question:**  
- It aims to extract aggregated behavioral data for commercial purposes.  
- The primary objective is to generate business value from anonymized user data.  
- The answer could be relevant to third-party companies (e.g., food brands).  
- It does not directly improve daily user interaction inside the app.  

**Expected usage of the answer:**  

The aggregated results can be used to establish partnerships, offer targeted promotions, or provide anonymized consumption insights to third-party businesses interested in student purchasing behavior.


### Type 5

**Question #10:**  
How does the use of automated expense registration features (bank integration, receipt scanning, and PDF extraction) affect user expense logging consistency?

**Why this is a Type 5 question:** 
- It combines feature analysis (Type 3) by evaluating the impact of automated functionalities.
- It analyzes user behavior and consistency patterns (Type 2 dimension).
- It supports strategic product decisions about promoting, improving, or prioritizing certain features.
- The results may be used both internally (product and business decisions) and externally (personalized recommendations or feature prompts for users).

**Expected usage of the answer:**  
The company can decide whether to invest more in automation features and, at the same time, encourage specific users to activate them if they improve consistency in expense tracking.

## 6. Visualization data Map
<img width="940" height="495" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/f512c09a-011e-4d15-84e6-bf053ed1d659" />



[Open in other tab](https://github.com/ISIS3510-202610-Team21/Wiki/blob/main/Images/VDMap.drawio.png)

