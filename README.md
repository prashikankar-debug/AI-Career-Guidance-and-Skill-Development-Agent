# AI Career Guidance and Skill Development Agent

A multi-agent AI assistant that helps students and professionals choose a career, find skill gaps and prepare for jobs.

> Status: project proposal and design.

## Problem

Many learners do not know which career suits them, which skills they are missing or what to learn next. Personal mentoring is not available to everyone.

## Agents

| Agent | Role |
|---|---|
| Career Knowledge | Retrieves job roles, skills and qualifications using RAG |
| Career Recommendation | Suggests career paths based on the user's profile |
| Skill Development | Finds skill gaps and creates a learning roadmap |
| Progress and Feedback | Reviews resumes, runs mock interviews and tracks progress |

## Technology Stack

- **IBM watsonx Orchestrate:** coordinates the agents
- **Langflow:** designs the agent flows
- **IBM Granite** (for example `ibm/granite-4-h-small`): reasoning and personalization
- **IBM watsonx.ai:** model deployment and embeddings
- **watsonx.governance:** AI governance
- **IBM Cloud:** hosting and scaling
- **IBM Bob:** development assistance
- **Streamlit or React:** dashboard

## How It Works

1. The user shares education, skills, interests and goals.
2. The orchestrator sends the request to the right agent.
3. RAG fetches career and course data.
4. Granite generates personalized guidance.
5. The roadmap is updated as the user progresses.

## Data Sources

O*NET, ESCO, National Career Service, SWAYAM and IBM SkillsBuild.

## Sample Prompt

> I am a 2nd year B.Tech CSE student. I know Python and want to work in data. Give me a roadmap.

## Responsible AI

The assistant does not guarantee jobs or salaries, avoids bias and does not ask for sensitive personal details. The final decision stays with the user.

## Future Scope

Job and internship matching, more Indian languages, voice and video mock interviews, mentor connect and a mobile app.
