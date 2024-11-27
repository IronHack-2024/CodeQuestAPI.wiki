## Overview
The implementation uses the **free version of Gemini AI**, a generative AI model, to create high-quality, practical multiple-choice questions tailored for junior full-stack developers. This approach automates the creation of engaging, context-rich educational content, balancing efficiency with cost-effectiveness.

---

## Why Use Gemini AI?

1. **Cost-Effective**: Utilizing the free tier allows us to leverage AI without incurring additional expenses.
2. **Scalability**: Automates question generation, saving significant time and effort for instructors or content creators.
3. **Consistency**: Ensures a uniform structure and difficulty level in questions.
4. **Customization**: Questions are customized to specific topics.
5. **Code Integration**: Enhances clarity and engagement by adding code examples when necessary.
6. **Error Reduction**: Minimizes human error in question crafting through structured AI prompts.

---

## How It Works

### 1. Prompt Creation  
The `createPrompt` function acts like a set of instructions for the AI. It clearly outlines what we want it to do, ensuring the generated content is useful and on point. Specifically, it:  

- **Sets the context**: Explains that the AI should create questions suitable for junior full-stack developers. This helps the AI focus on the right skill level and topics.  
- **Defines the format**: Specifies that the output should be a multiple-choice question in JSON format. This ensures the response is easy to process and use in our system.  
- **Adds rules for code snippets**: If including a short code example would make the question clearer or more engaging, the AI is instructed to add one. If not, it leaves the code part empty.  

**Example Prompt Structure:**
```javascript
const createPrompt = (topic) => {
    return `
    You are an expert programming instructor specialized in fullstack development. Generate a random multiple choice question in english suitable for junior fullstack developers. Focus on practical, real-world scenarios covering: ${topic}.
    Add a code example ONLY if the question would be clearer or more engaging, include a short, relevant code example.

    Return ONLY valid JSON like this example:
    {
        "question": "Question text here",
        "codeExamples": "Add a code snippet if needed, if not leave it empty",
        "answerOptions": [
            {"answer": "Option 1", "isCorrect": boolean},
            {"answer": "Option 2", "isCorrect": boolean},
            {"answer": "Option 3", "isCorrect": boolean},
            {"answer": "Option 4", "isCorrect": boolean}
        ],
        "explanation": "Explanation here"
    }
    Ensure there are no additional characters outside the JSON structure. Only return the JSON output.`;
};
```
### 2. Question Generation  
The `getQuestionsFromAI` function communicates with the Google Generative AI model using a configured API key. Here's how it works:  

- A **prompt** is sent to the AI, asking it to generate a question based on the provided topic.  
- The **model responds** with structured JSON data that we’ve instructed it to include:
  - The **question text**.  
  - **Optional code snippets** (included if relevant to clarify or enhance the question).  
  - **Answer options**, with one marked as correct.  
  - A **detailed explanation** to clarify the correct answer and provide additional context.  

This process allows the AI to create high-quality, structured multiple-choice questions with explanations, ready for use in a learning environment.

### 3. Free Tier Considerations
Using the free version of Gemini AI comes with certain limitations:

- **Request Limits**: The number of prompts per month is restricted. This requires careful planning to maximize output.
> * 15 RPM (Requests Per Minute)
> * 1 million TPM (Tokens Per Minute)
> * 1500 RPD (Requests Per Day)
- **Latency**: Responses may take longer due to server load on the free tier.

To mitigate these limitations:
- Generate questions in small batches to stay within request limits.
- Validate and refine the generated output manually.

### 4. Question Creation
The `generateQuestions` function generates multiple questions based on a given topic and amount:

* Loops through the required iterations.
* Adds a `"pending"` status to each question for easy tracking and later revision.
* Stores the generated questions in a database using `Questions.insertMany.`

### 5. API Integration
The `/api/v1/questions/ai` endpoint lets other systems access the AI-generated questions, making it easier to connect with and use the questions in different platforms.






