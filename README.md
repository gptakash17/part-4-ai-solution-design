## Task 2: Define the Business Problem

### What problem is being solved?
Insurance companies receive many claim requests every month. Checking all claims manually takes a lot of time. Some fake claims may be missed, and real customers may have to wait too long.

The problem is to create an AI system that can help find suspicious claims faster and make claim processing quicker.

### Who are the users or stakeholders?
The people involved are:

- Insurance claim staff
- Fraud investigation team
- Insurance company managers
- Customers who submit claims
- Technical team managing the AI system

### What is the current manual or traditional process?
Current process:

1. Customer submits a claim.
2. Staff collect and check claim documents.
3. Staff review the claim manually.
4. Suspicious claims are sent for further investigation.
5. Final decision is made to approve or reject the claim.

### What are the limitations of the current process?
Problems with the current process:

- Takes too much time
- Needs a lot of manual work
- Human mistakes can happen
- Fake claims may be missed
- Real customers may face delays
- Processing many claims is difficult
- Different staff may make different decisions

---

## Task 3: Identify the AI Task Type

### AI Task Type
**Anomaly Detection**

### Why is this AI task suitable?
Anomaly detection is suitable because insurance fraud is different from normal claims.

Most insurance claims are genuine, but some may be fake or suspicious. The AI system can learn normal claim patterns and identify unusual claims.

This helps the company:

- detect fraud faster
- reduce manual work
- speed up claim processing
- reduce financial losses

Since the goal is to find unusual or suspicious claims, anomaly detection is the best AI task type.


## Task 4: Data Requirement Plan

### Type of data needed
The AI system needs insurance claim-related data to identify suspicious claims.

Examples of required data:

- Claim ID
- Customer details
- Policy information
- Claim amount
- Claim date
- Type of claim
- Previous claim history
- Payment history
- Claim description
- Fraud investigation records

### Structured or unstructured data
The solution will mainly use **structured data** because most insurance claim information is stored in tables or databases.

Examples of structured data:

- claim amount
- customer age
- policy type
- number of previous claims
- claim date

Some **unstructured data** like claim descriptions or uploaded documents can also be used if needed.

### Input features
Possible input features for the AI model:

- Customer age
- Policy type
- Claim amount
- Number of previous claims
- Claim frequency
- Payment history
- Claim category
- Claim submission date
- Location information
- Claim description

### Target variable or labels
The target label will be:

**Fraudulent Claim (Yes/No)**

This helps the AI system identify whether a claim is suspicious or genuine.

### Data collection method
Data can be collected from:

- Insurance company claim databases
- Customer claim submission forms
- Historical claim records
- Fraud investigation reports
- Internal company transaction systems

### Data quality risks
Possible data quality risks include:

- Missing data
- Incorrect customer information
- Duplicate claim records
- Incomplete claim details
- Old or outdated records
- Biased historical fraud decisions

Good quality data is important for accurate AI predictions.


## Task 5: Model Recommendation

### Recommended Model
**Feed-forward Neural Network (FNN)**

### Why is this model appropriate?
A Feed-forward Neural Network is a good choice because insurance claim data is mostly structured data such as claim amount, customer details, policy information, and claim history.

This model can learn patterns from past claim records and help identify suspicious claims.

Reasons for choosing this model:

- Works well with structured business data
- Can detect complex fraud patterns
- Faster than manual claim checking
- Can process large numbers of claims
- Helps improve decision-making accuracy

The model will take claim information as input and predict whether a claim is normal or suspicious.

This makes it a suitable AI solution for insurance fraud detection.



## Task 6: Evaluation Plan

### Technical metrics
The AI solution will be evaluated using technical performance metrics such as:

- **Accuracy** – how many claims are correctly classified
- **Precision** – how many flagged fraud claims are actually fraud
- **Recall** – how many real fraud cases are successfully detected
- **F1-score** – balance between precision and recall

These metrics will help measure how well the AI model performs.

### Business metrics
The business success of the solution will be measured using:

- Reduction in manual claim review time
- Faster claim processing
- Reduction in fraud-related financial losses
- Lower operational costs
- Improved customer satisfaction

These metrics show the business value of the AI system.

### Possible failure cases
Possible problems with the AI system include:

- Genuine claims being marked as fraud
- Fraudulent claims being missed
- Poor predictions due to incomplete data
- Biased decisions from poor historical data

These issues must be monitored carefully.

### Human review or validation process
The AI system should support human experts instead of making fully automatic decisions.

Validation process:

1. AI checks incoming claims and identifies suspicious ones.
2. Suspicious claims are sent to the fraud investigation team.
3. Human experts review the flagged claims.
4. Final approval or rejection is made by staff.
5. Feedback from human reviewers can be used to improve the model.

This helps maintain fairness, accuracy, and trust in the system.


## Task 7: Responsible AI Considerations

### Bias in data
If the historical insurance data contains bias, the AI model may make unfair decisions.

For example, if past fraud investigations were biased, the AI may learn the same patterns and wrongly flag some customers.

### Incorrect predictions
The AI system may make mistakes.

Possible errors:

- Genuine claims may be marked as fraud
- Fraudulent claims may be missed

Incorrect predictions can cause delays, customer dissatisfaction, and financial losses.

### Privacy concerns
Insurance claim data contains sensitive customer information such as personal details, payment records, and claim history.

The company must protect this data and ensure secure storage and access.

### Over-reliance on AI
Staff should not depend completely on AI decisions.

AI should be used as a support tool because models can make errors or fail in unusual situations.

### Impact on users
Wrong AI decisions may negatively affect customers.

For example:

- delayed claim approvals
- unfair fraud investigation
- poor customer experience

The system should be designed to reduce harm to users.

### Need for human oversight
Human review is important for responsible AI use.

The AI can identify suspicious claims, but final decisions should be made by trained staff.

This helps improve fairness, trust, and accountability.

