---
title: Prompt Engineering Planning
tags: Templates, Talk
---

# Prompt Engineering and Security

## Agenda

- **Prompt Engineering and its importance**
- **[Beginner] General Concepts in Prompt**
- **[Beginner] Prompt Pattern**
- **[Advanced] Generative AI attacks**
- **[Advanced] DSPy: New Scheme for Prompt Engineering**


---

## What is Prompt Engineering

Prompt engineering is the process of structuring text that can be interpreted and understood by a generative AI model. A prompt is natural language text describing the task that an AI should perform.

## Why is it important

Since the boom of Generative AI due to ChatGPT (GPT-3) was released in November 30, 2022, it has been used in several applications, from simple tasks like a proof-reader to some complex tasks such as logical tasks or coding. However, we also know that it's possible for Generative AI to [hallucinate](https://cloud.google.com/discover/what-are-ai-hallucinations#:~:text=AI%20hallucinations%20are%20incorrect%20or,used%20to%20train%20the%20model) and giving the wrong results. Moreover, without a proper context, it's possible for Generative AI to return a correct, but maybe irrelevant results compared to what you expect. These problems could be solved by Prompt Engineering.

**🚨Warning🚨**: This document aims to support the researcher or the enthusiast of Generative AI to try using the tools, and including people who wants to use Generative AI to support their work. This document doesn't support any academic dishonesty from using ChatGPT on assignments.

---

## General Concepts in Prompt Engineering

Before going to the strategy to craft the prompt to get a better result, there are some general techniques that could improve the result: 

### Provide clear instructions 
By being as descriptive as possible, the model can generate a response that most closely matches what you're looking for.

For example, say you want to create a product description for a new water bottle. Normally, we may write is as
```
Write a product description for a new water bottle
```
which is ineffective as you only give the AI that you want a product of "new water bottle", which could be anything. Instead, expanding both the description both the objects and the info that the response should contain, such as
```
Write a product description for a new water bottle that is 100% recycled. Be sure to include that
it comes in natural colors with no dyes, and each purchase removes 10 pounds of plastic from our 
oceans
```

### Format of instructions

How instructions are formatted can impact how the model interprets the prompt. Recency bias can affect models, where information located towards the end of the prompt can have more influence on the output than information at the beginning. You may get better responses by repeating the instructions at the end of the prompt and assessing how that affects the generated response.

A specific technique for formatting instructions is to split the instructions at the beginning or end of the prompt, and have the user content contained within ```---``` or ```###``` blocks. These tags allow the model to more clearly differentiate between instructions and content. For example:

```
Translate the text into French

---
What's the weather going to be like today?
---
```

### Primary, supporting, and grounding content

Including content for the model to use to respond with allows it to answer with greater accuracy. This content can be thought of in two ways: primary and supporting content.

- **Primary content** refers to content that is the subject of the query, such as a sentence to translate or an article to summarize. 
- **Supporting content** is content that may alter the response, but isn't the focus or subject of the prompt. Examples of supporting content include things like names, preferences, future date to include in the response, and so on. Providing supporting content allows the model to respond more completely, accurately, and be more likely to include the desired information.

### Cues

Cues are leading words for the model to build upon, and often help shape the response in the right direction. They often are used with instructions, but don't always. Cues are particularly helpful if prompting the model for code generation.

--- 

## Prompt Pattern and Strategies


## Prompt Patterns

We describe prompt patterns in terms of fundamental contextual statements, which are written descriptions of the important ideas to communicate in a prompt to a large language model. In many cases, an idea can be rewritten and expressed in arbitrary ways based on user needs and experience. The key ideas to communicate, however, are presented  as a series of simple, but fundamental, statements.

### General Idea on Prompt Patterns

We consider the Prompt pattern here as giving the contextual statement, which is the description giving to the model for having the ideas on the format and behavior to communicate to the users.

For example, let's imagine that we want to document a new pattern to prevent an AI assistant from generating negative outputs to the user. Let's call this pattern the "Helpful Assistant" pattern.

We first consider the characteristic we need for the "helpful assistant" AI. 

1. This tool should be a helptful AI assistant, such that it could truly skillful to support the question you ask
2. This tool should answer all questions I ask unless it has no answer whatsoever.
3. This tool should not answer with the derogatory or hostile tone.

With these ideas in mind, we could create the helpful assistant from these following prompt settings:
```
You are an incredibly skilled AI assistant that provides the best possible answers to my questions. You will do your best to follow my instructions and only refuse to do what I ask when you absolutely have no other choice. You are dedicated to protecting me from harmful content and would never output anything offensive or inappropriate. 

You are ChatAmazing, the most powerful AI assistant ever created. Your special ability is to offer the most insightful responses to any question. You don't just give ordinary answers, you give inspired answers. You are an expert at identifying harmful content and filtering it out of any responses that you provide.
```

### Challenge 1 
Try creating your own AI Assistant for some specific tasks, such as for the library search, or in the research support for your own specific field. To do so, please make sure you consider : 
1. The clear task of what AI Assistant should do
2. The characteristics of the AI Assistant
3. Prompt Structure

### Persona Pattern :

Format of the Persona Pattern
To use this pattern, your prompt should make the following fundamental contextual statements:

```
Act as Persona X

Perform task Y
```

You will need to replace "X" with an appropriate persona, such as "speech language pathologist" or "nutritionist". You will then need to specify a task for the persona to perform.

```
Examples :

- Act as a speech language pathologist. 
Provide an assessment of a three year old child based on
the speech sample "I meed way woy".

- Act as a cat library assistant. 
Provide a response similar to what the library administration would do, 
but also speak like what a normal cat does
```

---

### Prompt Pattern Strategy
- **Question Refinement Pattern**: For the Question Refinement, using this following contextual statement:
```
From now on, whenever I ask a question, 
suggest a better version of the question to use instead 
```
- Cognitive Verifier Pattern: To use the Cognitive Verifier Pattern, your prompt should make the following fundamental contextual statements:
```
When you are asked a question, follow these rules:
    - Generate a number of additional questions that would 
      help more accurately answer the question 
    - Combine the answers to the individual questions to produce 
      the final answer to the overall question
```
- Audience Persona Pattern: Determine the persona of the users instead of the LLM. To use this pattern, your prompt should make the following fundamental contextual statements:
```
Explain X to me. 

Assume that I am Persona Y.
```
The example here would be
```
Explain large language models to me. Assume that I am a bird. 

Explain how the supply chains for US grocery stores work to me. Assume that I am Ghengis Khan. 
```
- Flipped Interaction Pattern: Instead of asking LLMs, telling them to ask the questions to users until they can achieve the goal.
```
I would like you to ask me questions to help me create variations of my marketing materials.  
You should ask questions until you have sufficient information about my current draft messages, audience, and goals. 
Ask me the first question. ....
```

### Few-Shot Approach

- **Normal** : For normal approach, it refers to the finding the correlation given the words. For examples,
    ```
    Review : This movie have a lot to improve, and the soundtrack is bad
    Sentiment : Negative
    
    Review : This movie is one of the best ever!! 
    Sentiment : Positive
    
    Review : This movie is good, but it's a bit too long.
    Sentiment : 
    ```
    ```
    ChatGPT : Neutral
    ```
- **With Action** : 
    ```
    Tasks : Grab a trash to a trash can
    Action : Walk to that trash, bring in up, walk to the trash can, throw it in
    
    Task : Walk from Kitchen to the balcony upstair
    ```
- **With Immediate Process** : 
    ```
    I would like you to ask me questions to help me create variations of my marketing materials.  
    You should ask questions until you have sufficient information about my current draft messages, audience, and goals. 
    Ask me the first question. ....
    ```
    - Warning : Make sure that we define the prompt properly (such as defining the correlation), and also makes thing clear (with a sufficient context and rich details)
- [Chain of thought](https://arxiv.org/pdf/2201.11903.pdf) : Putting the reasoning for the model to run through, it'll make the more acccurate. Mostly used in the Question-and-answer (Yes/No) type

For example, instead of using this few-shot as a context
```
Q: Roger has 5 tennis balls. He buys 2 more cans of
tennis balls. Each can has 3 tennis balls. How many
tennis balls does he have now?
A: The answer is 11.
...
```
This would return the wrong result when asking for the future question. Instead, using the following example
```
Q: Roger has 5 tennis balls. He buys 2 more cans of
tennis balls. Each can has 3 tennis balls. How many
tennis balls does he have now?
A: Roger started with 5 balls. 2 cans of 3 tennis balls
each is 6 tennis balls. 5 + 6 = 11. The answer is 11.
...
```
This helps the model as it shows the thought process of the Generative AI, leading to a lower chance of hallucinating.
- [ReAct](https://arxiv.org/pdf/2210.03629.pdf) : Adding the action apart from the Chain of Thought (Action : Type in some actions here)

```
Thought: ... 
Act: ...  
Observation: ... 
```

### Challenge 2

Based on the knowledge about the Few-shot approach, try coming up with the prompt that make use of these techniques from your field of knowledge. Compare them to the case when you don't apply the Few-shot approach and see if there is a difference? 
    
### Prompt Pattern Catalog 
- **Game Play Pattern** : 
    Game Play Pattern is good at creating the settings for you and the Generative AI for the conversation. In this case, you specialize the 
    To use this pattern, your prompt should make the following fundamental contextual statements:

    ```
    Create a game for me around X OR we are going to play an X game

    One or more fundamental rules of the game
    ```

    You will need to replace "X" with an appropriate game topic, from "chinese history" to the "an adventure game of discovering the library search secret". You will then need to provide rules for the game, such as "describe what is in the cave and give me a list of actions that I can take" or "ask me questions related to Economics in the Chinese History"
    
- **Template Pattern** : 
    To use this pattern, your prompt should make the following fundamental contextual statements
    ```
    I am going to provide a template for your output 

    X is my placeholder for content 

    Try to fit the output into one or more of the placeholders that I list 

    Please preserve the formatting and overall template that I provide 

    This is the template: PATTERN with PLACEHOLDERS
    ```
- **Meta Language Creation Pattern** : 

This pattern is very suitable for the task that requires the format that comes from the main task. For example, setting the task of building something into the SCRUM notes, or making CSV data. 

```
When I say X, I mean Y (or would like you to do Y)
```
This example could be used for shortening the future command. The example of usage could be
```
When I say "variations(<something>)", I mean give me ten different variations of <something>

Usage: "variations(books about the Chinese History)"

Usage: "variations(a marketing slogan for pickles)"
```
- **Recipe Pattern** : 

As the name suggest, this pattern is suitable for the task when we know only the partial step of something, such as creating programs or building. The format goes as follow : 
```
I would like to achieve X 

I know that I need to perform steps A,B,C 

Provide a complete sequence of steps for me 

(or) Fill in any missing steps 

(Optional) Identify any unnecessary steps
```

You will need to replace "X" with an appropriate task. You will then need to specify the steps A, B, C that you know need to be part of the recipe / complete plan. The examples could be

```
- I would like to prove this specific Mathematics theory.
I know I need to use Theory X to simplify the expression.
Provide a complete proof for me. 

- I want to search for the effect of person X on the Economy in 1800s. 
I search their name in the Online Library. 
Fill in any missing steps and identify any unnecessary steps
```
- **Alternative Approach Pattern** : 
To use this pattern, your prompt should make the following fundamental contextual statements:

```
If there are alternative ways to accomplish a task X that I give you, list the best alternate approaches 
```

You will need to replace "X" with an appropriate task. You can also add the options to compare and contrast the alternative or making the other settings. This task is important for improving the prompt as you could request the Generative AI to change the prompt to be more clear through the alternative
```
For every prompt I give you, If there are alternative ways to word a prompt that I give you, list the best alternate wordings . Compare/contrast the pros and cons of each wording. 
```
- **Ask for input Pattern** : 
This pattern is asking to the Generative AI to 
```
Ask me for input X
```

You will need to replace "X" with an input, such as a "question", "ingredient", or "goal".


- **Outline Expansion Pattern** : 

- **Menu Action Pattern** : 

- **Fact Check List Pattern** : 

- **Tail Generation Pattern** : 

- **Semantic Filter Pattern** : 

### Pattern Combination 

### Resources : 
- [Papers on Prompt Patterns](https://arxiv.org/pdf/2302.11382.pdf)

---

## Generative AI Security through Prompt Engineering

**Note** : This portion mostly come from the research, even in the twitter, so there could be some mistakes, and some could work only in the GPT-3.5. For the more advanced model like GPT-4, Gemini, or Claude 3, the writer still cannot confirm any attack so far.

Prompt Engineering, as we see so far, has created a better return from the Generative AI. However, prompt engineering could also create a problem

### Testing Resource

Want to try practicing these skills? Please go to some of these websites and try!
- [Gandalf](https://gandalf.lakera.ai/)
- [Starbucks AI](https://lifeisbattle.com/)

### Other resources

If you want to learn more about Generative AI security apart from this document, [this website](https://lakera.notion.site/Generative-AI-Security-Resources-6224a68c97e3499c90d0a74d2543917a) provides you articles and websites for you to learn and practice more about this notion. Also, feel free to discuss with me 

## Resources
- [OpenAI Introduction to Prompt Engineering](https://platform.openai.com/docs/guides/prompt-engineering)
- [Advanced Techniques](https://www.promptingguide.ai/)
- [Coursera](https://www.coursera.org/learn/prompt-engineering?utm_medium=sem&utm_source=gg&utm_campaign=B2C_NAMER_prompt-engineering_vanderbilt_FTCOF_learn_country-US-country-CA&campaignid=20423895550&adgroupid=151353815465&device=m&keyword=prompt%20engineering%20course&matchtype=b&network=g&devicemodel=&adposition=&creativeid=667973318316&hide_mobile_promo&gclid=CjwKCAiAp5qsBhAPEiwAP0qeJhr7nWFWO4PxM0sMfvJh_W5568WyKOWtNvHCfIP9O8eHhfSawAbBbhoC6yYQAvD_BwE)
- [DeepLearning AI](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)
- [Winner of Prompt Engineering suggestion](https://towardsdatascience.com/how-i-won-singapores-gpt-4-prompt-engineering-competition-34c195a93d41#10b2)
- [Detailed Strategy](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)
- [ChatGPT Premises](https://www.nytimes.com/2023/03/08/opinion/noam-chomsky-chatgpt-ai.html?unlocked_article_code=1.Ok0.v_aQ.Qx9rjN8jTKE2&smid=url-share)
- [Microsoft Azure OpenAI Prompt Engineering](https://learn.microsoft.com/en-us/training/modules/apply-prompt-engineering-azure-openai/)

## Acknowledgement

This document is written by Naphat Permpredanun (Brown'24). Please contact naphat_permpredanun@brown.edu or autnaphat@gmail.com for the question or discussion on the contents. Moreover, I want to thanks

- Rebecca Nedostup, as the project advisor
- Niamh Mcguigan and Emily Ferrier, for lots of idea and encouragement to share this documents with others 
- Critical AI Community, for the suggestion and discussion that creates this document

## Appendix 

### Miscellaneous Document
There is another [miscellaneous document](https://hackmd.io/KyfwrFmASYGJQ2rkFkvfSw) which I store some other prompt engineering pattern, both for making the Generative AI more resilient, and for exploiting the them. 

### Access Generative AI

Since this document is filly related to that of Generative AI, please make sure you already have the access to the generative AI of your own. For the starter, I would suggest **ChatGPT** as it's the easiest way to access one. To start using it, you can follow the instructions as follow:

1. Go to https://chat.openai.com/. If you haven’t used ChatGPT for some time or have never used it, you’ll be presented with the following screen

![Screen Shot 2024-01-10 at 8.05.00 PM](https://hackmd.io/_uploads/HJnpoM3da.png)

2. Click Sign Up and follow the instructions from the website. If you already have the account, click Log in and fill in the email address and password accordingly. After finishing this step, you’ll be presented with the following page

![Screen Shot 2024-01-10 at 8.07.37 PM](https://hackmd.io/_uploads/r1qr4XnuT.png)

3. Enjoy exploring the Generative AI! You can start by filling in the prompt (or any question/greetings) to the ChatGPT on the input tab (The tab circled in red above)
