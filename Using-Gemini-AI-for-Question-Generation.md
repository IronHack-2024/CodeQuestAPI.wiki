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


