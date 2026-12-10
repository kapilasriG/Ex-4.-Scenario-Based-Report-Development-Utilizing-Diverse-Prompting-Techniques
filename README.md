# EX.NO.4 – DEVELOPMENT OF AN AI-BASED RETAIL CUSTOMER SUPPORT CHATBOT USING DIVERSE PROMPTING TECHNIQUES

**DATE:** 10/12/2026  
**NAME:** KAPILASRI G  
**REGISTER NUMBER:** 212225040170

## 1. AIM

To develop a virtual customer-support chatbot for an online retail platform using different AI prompting techniques. The experiment focuses on generating suitable responses for customer questions related to product details, payment issues, order delivery, cancellation and product replacement.

## 2. INTRODUCTION

Artificial Intelligence plays an important role in modern online shopping applications. Customers frequently need assistance regarding product availability, delivery information, payment methods and return procedures.

Handling all customer questions manually can consume more time and require additional employees.

An AI-powered chatbot helps solve this problem by automatically understanding customer questions and generating appropriate responses.

In this experiment, a chatbot named **RetailAssist AI** is developed using six different prompting techniques. Each technique provides instructions to the AI system in a different way to generate useful and understandable answers.

## 3. OBJECTIVES

The main objectives of this experiment are:

1. To understand the working of AI-based customer-support chatbots.
2. To study different prompt engineering techniques.
3. To prepare suitable prompts for retail customer interactions.
4. To generate responses for common shopping-related questions.
5. To compare the behaviour of AI responses using different prompting methods.
6. To improve the accuracy, clarity and usefulness of chatbot communication.

## 4. ALGORITHM

1. Identify the requirements of an online retail customer-support system.
2. Select common customer queries related to shopping and product services.
3. Create an AI chatbot with a suitable role and purpose.
4. Prepare prompts using six different prompting techniques.
5. Enter the prompts into an AI chatbot and generate responses.
6. Record the responses produced by the AI system.
7. Examine the generated answers for correctness and relevance.
8. Compare the performance of different prompting techniques.
9. Identify the most suitable technique for each customer-support activity.
10. Prepare the final experimental report based on the observations.

## 5. SCENARIO DESCRIPTION

Consider an online shopping company named **QuickCart Retail**, which sells different products such as mobile phones, electronic accessories, clothing and household items.

The company receives several customer questions every day. Customers may ask about product prices, delivery dates, payment confirmation, order cancellation and replacement services.

To provide faster assistance, the company introduces an AI chatbot called **RetailAssist AI**.

The chatbot is expected to:

- Provide basic product information.
- Explain available payment options.
- Help customers understand order status.
- Guide customers through cancellation procedures.
- Assist with damaged or incorrect product complaints.
- Provide delivery-related information.

The chatbot should communicate in a friendly, professional and understandable manner.

## 6. PROMPTING TECHNIQUES AND IMPLEMENTATION

### 6.1 ZERO-SHOT PROMPTING

**Definition:**

Zero-shot prompting is a technique where an AI model receives an instruction without any previous examples. The model uses its existing knowledge to understand the question and generate an answer.

**Prompt:**

```text
You are RetailAssist AI, a customer-support chatbot
for an online shopping platform.

A customer wants to purchase a smartwatch within
a budget of ₹2500.

Suggest what features the customer should check
before purchasing. Explain in simple and polite
language.
```

**Expected Output:**

Sure! Before purchasing a smartwatch under ₹2500, consider these features:

1. Battery life – Check how long the battery lasts.
2. Display – Look for a clear and readable screen.
3. Fitness tracking – Check the available health and activity features.
4. Compatibility – Ensure it supports your mobile phone.

Choose a smartwatch based on your requirements and budget.

**Advantages:**
- Simple and easy to use.
- Does not require example responses.
- Suitable for general customer questions.

**Applications:**
- Product information.
- Basic customer queries.
- General shopping assistance.

### 6.2 ONE-SHOT PROMPTING

**Definition:**

One-shot prompting provides one example to the AI model before asking it to answer a new question. The example helps the AI understand the expected response format and communication style.

**Prompt:**

```text
Example:

Customer:
"How can I check my order status?"

Assistant:
"Open the My Orders section, select your
purchase and click Track Order to view
the delivery information."

Now answer the following question using
the same response style.

Customer:
"How can I change my registered mobile number?"
```

**Expected Output:**

You can update your registered mobile number by opening the Account Settings section. Select Personal Information, enter your new mobile number and complete the required verification process.

**Advantages:**
- Provides an example for the AI to follow.
- Maintains a consistent response format.
- Helps generate more organized answers.

**Applications:**
- Account-related support.
- Customer instructions.
- Frequently asked questions.

### 6.3 FEW-SHOT PROMPTING

**Definition:**

Few-shot prompting provides multiple examples before asking the AI to answer a new question. These examples help the model identify the expected pattern and produce similar responses.

**Prompt:**

```text
You are a customer-support assistant.

Example 1:

Customer:
"Can I cancel my purchase?"

Assistant:
"Yes, you may request cancellation if the
order is eligible. Visit My Orders and
check the cancellation option."

Example 2:

Customer:
"Where can I find my invoice?"

Assistant:
"Open My Orders, select your purchased
product and choose Download Invoice."

Example 3:

Customer:
"How can I contact customer support?"

Assistant:
"Visit the Help Centre section of the
website to find the available support
options."

Now answer:

Customer:
"How can I save a product for later?"
```

**Expected Output:**

You can save a product by clicking the Add to Wishlist option on its product page. You can view your saved products later from the Wishlist section of your account.

**Advantages:**
- Helps maintain a consistent answering style.
- Useful for repeated customer questions.
- Provides better control over response structure.

**Applications:**
- Online shopping assistance.
- Customer-service FAQ systems.
- Product-related guidance.

### 6.4 CHAIN-OF-THOUGHT PROMPTING

**Definition:**

Chain-of-thought prompting encourages the AI model to consider the important parts of a problem before providing its final answer. It is useful for questions involving multiple possible causes or solutions.

**Prompt:**

```text
You are an experienced online shopping support assistant.

Customer:
"I received a message saying my payment was
completed, but the website shows that my
order is still pending."

Consider the possible reasons for this issue.
Provide a clear explanation and suitable
actions the customer should take.

Do not request sensitive banking information.
```

**Expected Output:**

Your payment and order status may take some time to update.

Possible reasons include:

1. The payment confirmation may still be processing.
2. The shopping website may not have received the final payment update.
3. A temporary technical issue may have occurred.

**Suggested Actions:**

- Wait for a short period and refresh the order page.
- Check your payment confirmation through the official payment application.
- Avoid making another payment until the first transaction is verified.
- Contact customer support with your transaction reference if the issue continues.

**Advantages:**
- Helps organize complex information.
- Considers different possible situations.
- Produces more complete answers.

**Applications:**
- Payment-related problems.
- Order-status issues.
- Multi-step customer queries.

### 6.5 ROLE PROMPTING

**Definition:**

Role prompting assigns a particular role or identity to the AI system. It guides the model to respond according to the responsibilities and communication style of that role.

**Prompt:**

```text
Act as a professional customer-care manager
working for an online retail company.

Your responsibility is to help customers
politely and provide suitable solutions.

Customer:
"I ordered a blue backpack, but I received
a black one instead."

Apologize for the inconvenience and explain
the general replacement procedure.
```

**Expected Output:**

We are sorry for the inconvenience caused.

You can request a replacement by following these steps:

1. Open the My Orders section.
2. Select the backpack you purchased.
3. Choose the Return or Replacement option, if eligible.
4. Select Incorrect Product Received as the reason.
5. Submit your request.

Our support team can assist you with the next steps according to the store's replacement policy.

**Advantages:**
- Maintains a professional communication style.
- Makes responses more suitable for the assigned task.
- Improves customer interaction.

**Applications:**
- Customer-care services.
- Virtual shopping assistants.
- Complaint management.

### 6.6 CONTEXTUAL PROMPTING

**Definition:**

Contextual prompting provides background information along with the customer's question. It helps the AI understand the situation more accurately and generate a relevant response.

**Prompt:**

```text
Context:

A customer purchased a laptop from an online
shopping website three days ago. The order
has been confirmed but has not yet been shipped.

Customer:
"Can I change the delivery address before
the product is dispatched?"

Provide a suitable answer based on the
given information.
```

**Expected Output:**

Yes, you may be able to change the delivery address because your order has not yet been dispatched.

Please follow these steps:

1. Log in to your shopping account.
2. Open the My Orders section.
3. Select your laptop order.
4. Check whether the Edit Address option is available.
5. Save the updated address if the system permits it.

If the option is unavailable, contact customer support immediately to check whether the change can be made.

**Advantages:**
- Uses background information effectively.
- Produces situation-specific answers.
- Reduces irrelevant responses.

**Applications:**
- Delivery management.
- Order modification.
- Personalized customer assistance.

## 7. COMPARISON OF PROMPTING TECHNIQUES

The six prompting techniques have different purposes and advantages.

| Technique | Input Method | Main Purpose |
|---|---|---|
| Zero-Shot | Direct instruction | General answers |
| One-Shot | One example | Following a response pattern |
| Few-Shot | Multiple examples | Consistent responses |
| Chain-of-Thought | Guided problem consideration | Complex questions |
| Role Prompting | Assigned role | Professional communication |
| Contextual | Background information | Situation-based answers |

## 8. EVALUATION CRITERIA

The chatbot responses can be evaluated using the following parameters.

| Criteria | Description |
|---|---|
| Accuracy | Whether the answer contains correct information |
| Relevance | Whether the answer matches the customer's question |
| Clarity | Whether the response is easy to understand |
| Completeness | Whether all important details are included |
| Customer Satisfaction | Whether the response is helpful and polite |

Each response can be given a score between 1 and 5.

- 1 – Poor
- 2 – Below Average
- 3 – Average
- 4 – Good
- 5 – Excellent

## 9. SAMPLE RESULT ANALYSIS

The following scores are illustrative examples of how the six techniques can be evaluated.

| Prompting Technique | Accuracy | Relevance | Clarity | Completeness | Usefulness |
|---|---:|---:|---:|---:|---:|
| Zero-Shot | 4 | 5 | 5 | 4 | 4 |
| One-Shot | 5 | 5 | 5 | 4 | 5 |
| Few-Shot | 5 | 5 | 5 | 5 | 5 |
| Chain-of-Thought | 5 | 5 | 4 | 5 | 5 |
| Role Prompting | 5 | 5 | 5 | 4 | 5 |
| Contextual | 5 | 5 | 5 | 5 | 5 |

**Observation:**

- Zero-shot prompting is suitable for simple questions.
- One-shot prompting helps the chatbot follow a given example.
- Few-shot prompting maintains a similar response pattern.
- Chain-of-thought prompting is useful for problems requiring multiple considerations.
- Role prompting improves professional communication.
- Contextual prompting provides answers based on the customer's situation.

*Note: These scores are sample values. Actual evaluation should be performed using the responses generated during the experiment.*

## 10. APPLICATIONS OF AI CHATBOTS IN RETAIL

**1. Product Recommendation:** Helps customers identify products based on their requirements and budget.

**2. Order Management:** Provides information about order confirmation and delivery status.

**3. Payment Assistance:** Helps customers understand common payment-related issues.

**4. Return and Replacement:** Explains the general procedure for returning or replacing products.

**5. Customer Communication:** Provides quick answers to frequently asked questions.

**6. Shopping Assistance:** Helps customers navigate different sections of an online shopping platform.

## 11. ADVANTAGES OF AI-BASED CUSTOMER SUPPORT

1. Provides quick responses to common customer questions.
2. Reduces repetitive manual customer-support work.
3. Improves the availability of basic assistance.
4. Maintains consistent communication.
5. Helps customers find information easily.
6. Supports better management of customer queries.
7. Improves the overall online shopping experience.

## 12. LIMITATIONS

1. AI may sometimes generate incorrect information.
2. Complex complaints may require human assistance.
3. The chatbot depends on the quality of the provided information.
4. Incorrect prompts can produce irrelevant answers.
5. Customer policies must be updated regularly.

## 13. FUTURE ENHANCEMENTS

The chatbot can be improved by introducing additional features such as:

- Multilingual customer support.
- Voice-based communication.
- Product recommendation systems.
- Integration with live order-tracking services.
- Human-agent support for complicated complaints.
- Personalized assistance based on customer preferences.

## 14. CONCLUSION

The experiment demonstrates the development of an AI-based retail customer-support chatbot using six different prompting techniques. Zero-shot, one-shot, few-shot, chain-of-thought, role and contextual prompting methods were studied and applied to different customer situations.

Each technique provides a different approach to generating AI responses. The experiment shows that prompt selection plays an important role in improving the relevance, clarity and usefulness of chatbot communication.

An effective combination of these techniques can help retail organizations provide faster customer assistance and improve the overall shopping experience.

## 15. RESULT

Thus, an AI-powered retail customer-support chatbot was successfully designed using six different prompting techniques. The prompts were created and tested with various customer-related questions. The generated sample responses were examined and compared based on their accuracy, relevance, clarity and usefulness.

The experiment demonstrates that different prompting methods can be applied to develop an effective and user-friendly AI customer-support system.
