This application using NestJS, Prisma, PostgreSQL and Typescript. Mainly this NestJS application will serve API that can do these:
1. API for sent the selected model and queries/questions to the Python app and save the response to NestJS' database
2. API for listing all of the conversations
3. API for show specific conversation with the list of question/answer related of that conversation.

I have an assumption to the "conversations" on this task, I'll assume that 1 conversation can related to more than one question. So, I made the API sent the bulk questions to indicate those questions are in one group of conversations with the same selected LLM Model.

For example, the payload of one conversation will be:
> data: { title: string; model: string, questions: string[] }
with the detail like this:
- title: conversation's title
- model: selected LLM Model (llama2/mistral)
- array of questions: list of questions (string)

Detail of these APIs will be on [Postman API Documentation folder NestJS](https://www.postman.com/nrmld/workspace/hyperhire-distributed-llm-assignment-noor-maulida/folder/158398-4feb623d-453c-46ca-91fd-0fd24d57f697?action=share&source=copy-link&creator=158398&ctx=documentation).

