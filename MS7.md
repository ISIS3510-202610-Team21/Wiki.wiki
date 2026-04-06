
# 1. Value Proposition of the Solution

To refine our value proposition, we reviewed several existing financial and expense-management solutions that address parts of the problem space, but not the full combination of student-specific needs identified in our research.

### Relevant Existing Solutions

- [YNAB](https://www.ynab.com/features)  
  Focuses on budgeting, bank synchronization, goal tracking, and cross-device access.

- [PocketGuard](https://play.google.com/store/apps/details?id=com.pocketguard.android.app&hl=es_CO)  
  Focuses on budgeting, recurring bills and subscriptions, spending insights, and a "leftover" spendable amount.

- [Splitwise](https://www.splitwise.com/)  
  Focuses on shared expenses, balances, and settling debts among friends, roommates, trips, and groups.

- [Rocket Money](https://www.rocketmoney.com/feature/manage-subscriptions)  
  Focuses on subscription tracking, recurring charges, and bill management.

- [Monarch Money](https://www.monarchmoney.com/)  
  Focuses on account aggregation, budgeting, planning, collaboration, and goal setting.

- [Expensify](https://use.expensify.com/receipt-scanning-app)  
  Focuses on receipt scanning and automatic expense creation from uploaded receipts.

### What Makes Our Solution Different

Most existing solutions solve only one or two parts of the problem. Some apps are strong in budgeting and account aggregation, others are strong in shared expenses, and others focus on receipt scanning or subscription management. However, our proposed solution combines these capabilities in a single mobile experience specifically designed for university students.

Our app is differentiated by the following aspects:

- It is designed around the financial reality of university students, not generic adult households or corporate users.
- It combines automatic expense tracking, receipt upload, shared expense pools, and safe-to-spend calculations in one system.
- It includes student-centered features such as academic vs. personal expense separation, financial seasonality awareness, and support for lump-sum semester income.
- It incorporates behavioral support mechanisms such as smart notifications, financial challenges, and contextual advice to reduce emotional spending and improve consistency.
- It frames budgeting as a low-friction, supportive, and mobile-first experience rather than as a restrictive manual task.

### Refined Value Proposition

Our value proposition is to provide university students with an integrated mobile financial companion that transforms fragmented expense tracking into proactive financial control. Unlike existing apps that specialize in only one dimension of personal finance, our solution unifies expense automation, receipt processing, shared expense management, safe-to-spend guidance, and behavioral support in a single student-centered platform.

This makes the solution especially valuable for students because it addresses not only tracking, but also prediction, motivation, and the social nature of university spending. By combining automation with context-aware financial guidance, the app helps students reduce stress, prevent overspending, and build sustainable habits that extend beyond university life.

# 2. Important Aspects of the UI/UX Design

### 2.1 Colour Palette and Rationale

Our UI color palette is built around `#44C669` as the main brand color, supported by `#FBBE2B`, `#297DE7`, and `#FF632D`, and complemented by black, white, and lighter or darker variants of these same tones for hierarchy, states, and visual balance.

<img width="640" height="360" alt="Colour Palette" src="https://github.com/ISIS3510-202610-Team21/Wiki/blob/main/Images/Colour%20Palette.png" />

[Open in other tab](https://github.com/ISIS3510-202610-Team21/Wiki/blob/main/Images/Colour%20Palette.png) 

- `#44C669` is the primary color of the application. It represents positive financial behavior, savings progress, confirmation, and healthy financial habits. Green was selected as the dominant color because it naturally aligns with the ideas of growth, stability, and control, while also helping the app feel supportive and encouraging rather than stressful or restrictive.
- `#297DE7` acts as a secondary trust and structure color. Blue reinforces clarity, reliability, and order, which is especially important in a finance app where users need to feel confidence in the information being presented.
- `#FBBE2B` is used as a warm attention color. It highlights important actions, informative states, and areas that require user awareness without creating unnecessary alarm.
- `#FF632D` is reserved for emphasis, urgency, or alert states, such as overspending warnings or high-attention notifications.

Black and white provide contrast, readability, and neutrality, while intermediate variants of the main colors are used to create softer surfaces, selected states, hover states, section differentiation, and visual depth.

This palette was selected to create a financial experience that feels approachable, optimistic, and action-oriented. Instead of relying only on cold or overly corporate visual codes, the interface combines trust, warmth, and energy to reduce financial anxiety and support continuous engagement. In particular, the dominance of green reinforces the idea that the application is not only about tracking money, but also about helping students build healthier and more sustainable habits over time.


### 2.2 Fonts

The main fonts used in the application are Nunito and Recursive.

- Nunito is used as the primary UI font because of its rounded geometry, high readability, and approachable appearance. It supports a friendly and modern tone, which is especially valuable in a finance app aimed at students, where the experience should feel accessible rather than intimidating.
- Recursive is used as a complementary font to provide visual contrast and a more distinctive character in selected headings, highlights, or branded elements. Its flexibility and contemporary feel help reinforce the app’s identity.

Together, these two fonts support the overall design intention of combining friendliness, clarity, and a slightly playful tone without sacrificing legibility or consistency.

### 2.3 Icons and Images

For the interface components and iconography, the design was based on Material Design resources in Figma. This decision ensures visual consistency, familiarity, and adherence to widely accepted mobile usability conventions.

- Buttons and UI components were based on the Material 3 Design Kit:
  [Material 3 Design Kit – Figma Community](https://www.figma.com/design/yvoxuSapZJlJj7SqYBnomc/Material-3-Design-Kit--Community-?node-id=55141-14169&p=f&t=N37PwsMtQn8FBCof-0)

- Icons were taken from the Material Design Icons Figma file:
  [Material Design Icons – Figma Community](https://www.figma.com/design/YIBCyuQcFh0XUL6IDu16BW/Material-Design-Icons--Community-?t=XoHtpvOMVGKnHDL4-0)

Using Material-based icons and interface elements provides several advantages:
- It improves recognizability and learnability, since users are already familiar with these visual conventions from Android and other modern apps.
- It supports consistency across screens and interactions.
- It reduces ambiguity in navigation and action feedback.

In addition to these standardized resources, the app includes a custom ant mascot that was designed specifically for the project by William. This mascot is an original visual asset and therefore does not require external attribution. The ant reinforces the app’s identity by symbolizing organization, consistency, small efforts accumulated over time, and collective intelligence, all of which are strongly aligned with the app’s financial and behavioral goals.

### 2.4 UI Prototype

The high-fidelity UI prototype of the application was developed in Figma and is available at the following link:

[Finance App UI Prototype – Figma](https://www.figma.com/design/Hs2qHgXsfcAxyN2iixgpZe/FinanceApp?node-id=90-7712&t=4UmDp2mcmkxGDGje-0)

The prototype reflects the mobile-first nature of the solution and includes the main interaction flows required by the proposed value proposition. Through the prototype, users can explore the visual structure and interaction logic of key features such as expense registration, budgeting, safe-to-spend feedback, shared expenses, analytics, and financial goal setting.

The prototype was designed to maintain low-friction interaction, visual consistency, and fast recognition of key financial information. It prioritizes clarity of hierarchy, immediate feedback, and accessible action points, which are essential in a context where users may interact with the app quickly and repeatedly throughout the day.

### 2.5 Navigational Patterns

The app’s navigational patterns were also developed in Figma as part of the same prototype:

[Finance App Navigation and Screens – Figma](https://www.figma.com/design/Hs2qHgXsfcAxyN2iixgpZe/FinanceApp?node-id=90-7712&t=4UmDp2mcmkxGDGje-0)

The navigation follows a mobile-first pattern that privileges simplicity, direct access, and low cognitive load. Since the app is intended for students who may need to log expenses quickly, check their budget in transit, or review goals in short sessions, navigation was designed to minimize the number of steps required to access high-frequency actions.

The navigational structure emphasizes:
- Fast access to core actions such as registering expenses, viewing budgets, and checking analytics.
- Clear separation between operational tasks, summaries, and goal-oriented features.
- Familiar interaction patterns based on Material Design conventions.
- Smooth transitions between expense tracking, financial analysis, and planning features.

This pattern supports both frequent quick-use scenarios and more reflective sessions, such as reviewing weekly summaries or planning savings goals. As a result, the navigation contributes directly to the app’s value proposition by making financial control feel immediate, clear, and manageable.


# 3. Value of CAS and Smart Features

### How do the smart features help me to generate value?

Our smart features transform financial management from a tedious manual chore into a zero-friction experience. The primary value generated here is the drastic reduction of cognitive load, which is the leading reason students abandon traditional budgeting apps. Currently we have two smart features:

## Auto Expense Categorization:
By automatically classifying transactions via Google Pay and leveraging collective historical data, the app provides effortless accuracy. For a student, the value lies in having a real-time, high-fidelity breakdown of their spending (e.g., "Academic Supplies" vs. "Social Dining") without spending a single minute on data entry. This ensures the user always has a clear, up-to-date financial picture to support better decision-making.

## Smart Spending Advices:
The value here is the identification of "invisible" patterns. While a student might not notice a 15% uptick in coffee spending over a week, the system does. By flagging these subtle shifts in habit, the feature prevents "financial bleeding"—those small, recurring expenses that derail a monthly budget. It provides the user with a "course correction" before the damage to their semester savings is done.

### How do the CAS features help me to generate value?

Our Context-Aware System (CAS), "The Habit Fixer," generates value by closing the "Intention-Action Gap." Most financial apps are historical (showing you what you did wrong); our CAS is interventional (preventing you from doing wrong in the moment).

## The Habit Fixer:
The core value is Contextual Guidance. By synchronizing the university schedule with GPS data and historical "spending peaks," the system intervenes at the exact moment of vulnerability—such as right after a stressful exam or during a long gap between classes.

It generates value by acting as a real-time financial coach. Receiving a notification just as the user approaches a high-cost restaurant where they typically overspend forces a moment of reflection. This "nudge" helps students maintain their long-term goals (like saving for a trip or a new laptop) by curbing impulsive decisions in the physical world. It transforms the app from a passive observer into an active protector of the student's financial well-being.

# 4. Aplications of UX/UI aspects into the app

### View 1: Login Screen
<img width="412" height="917" alt="Login" src="https://github.com/user-attachments/assets/f4bb09eb-8c09-47d0-bcd5-d2da27dd3beb" />

### View 2: Home Screen
<img width="412" height="1128" alt="Home" src="https://github.com/user-attachments/assets/bd005331-1d07-4a6e-83c5-9028554ecfc0" />

### View 3: Notifications Screen
<img width="412" height="917" alt="Notifications" src="https://github.com/user-attachments/assets/b1167435-f40b-4b93-b408-0fa8e507490e" />

### View 4: Profile Screen
<img width="412" height="917" alt="Profile" src="https://github.com/user-attachments/assets/b1632927-5291-4d75-a2bd-342dc14d99b6" />

### View 5: Goals Screen
<img width="412" height="917" alt="Goals" src="https://github.com/user-attachments/assets/9a34818c-ce18-4850-8964-de06bc5ce556" />

### View 6: Budget and Income Screen
<img width="412" height="917" alt="Budget and Income" src="https://github.com/user-attachments/assets/a0bc4f54-20a0-41f3-99bd-31bc62bc0d15" />

### View 7: New Expense Screen
<img width="412" height="917" alt="New Expense" src="https://github.com/user-attachments/assets/ab9b13c6-68e1-44b1-988a-caa4e1887afa" />

### View 8: New Receipt Screen
<img width="412" height="917" alt="New Receipt" src="https://github.com/user-attachments/assets/5636371e-1bd6-4900-8e99-a615ef9cfc68" />

### View 9: Labeling Expense Screen
<img width="412" height="917" alt="Labeling" src="https://github.com/user-attachments/assets/b1c58acc-99d8-40d7-bcdd-5d4bb60c699d" />

### View 10: New Income Screen
<img width="412" height="917" alt="New Income" src="https://github.com/user-attachments/assets/944c46b3-e05d-46db-8818-0f216e643b89" />

### View 11: New Goal Screen
<img width="412" height="917" alt="New Goal" src="https://github.com/user-attachments/assets/b479ae18-990b-490c-b187-3fb93301dd7d" />

### View 12: Smart Notification
<img width="412" height="917" alt="Smart Notification" src="https://github.com/user-attachments/assets/cfaf370c-082e-4287-b869-85469e305aea" />



