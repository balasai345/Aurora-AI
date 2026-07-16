\# Aurora AI

\## System Architecture Document (SAD)



Version: 1.0



Status: Approved



Author: Architecture Team



\---



\# 1. Purpose



This document defines the complete system architecture of Aurora AI.



It describes how every component communicates, the responsibilities of each service,

and the overall deployment model.



\---



\# 2. Architecture Principles



Aurora follows:



• Clean Architecture



• Event Driven Architecture



• Domain Driven Design (Lightweight)



• Modular Services



• API First



• Queue Based Processing



• Provider Adapter Pattern



\---



\# 3. High-Level Architecture



&#x20;                  NotebookLM



&#x20;                       │



&#x20;                       ▼



&#x20;           Google Drive Input Folder



&#x20;                       │



&#x20;                       ▼



&#x20;                Google Drive Trigger



&#x20;                       │



&#x20;                       ▼



&#x20;                    n8n Workflow



&#x20;                       │



&#x20;                       ▼



&#x20;                 Aurora Backend API



&#x20;                       │



&#x20;                Create Processing Job



&#x20;                       │



&#x20;                       ▼



&#x20;              BullMQ Processing Queue



&#x20;                       │



&#x20;         ┌─────────────┼─────────────┐



&#x20;         ▼             ▼             ▼



&#x20;  Translation      Voice       Rendering



&#x20;         ▼             ▼             ▼



&#x20;               Publishing Service



&#x20;                       ▼



&#x20;      Google Drive + YouTube + Report



\---



\# 4. Components



\## 4.1 n8n



Responsibilities



• Watch Google Drive



• Trigger Aurora



• Send notifications



Must NOT



• Translate



• Generate voice



• Render videos



• Make AI decisions



\---



\## 4.2 Aurora Backend



Responsibilities



• Job creation



• Authentication



• Validation



• Queue management



• Configuration



• Logging



• API



Aurora Backend is the system brain.



\---



\## 4.3 Worker



Responsibilities



Execute queued jobs.



Workers are stateless.



Workers may scale horizontally.



\---



\## 4.4 Translation Service



Responsibilities



Transcript Translation



Glossary



Translation Memory



Prompt Selection



QA



Provider Adapter



\---



\## 4.5 Voice Service



Responsibilities



Voice Selection



Voice Cache



SSML



Audio Generation



Pronunciation



Alignment



\---



\## 4.6 Rendering Service



Responsibilities



Merge Audio



Generate Subtitle



Replace Narration



Render MP4



Preserve NotebookLM visuals



\---



\## 4.7 Publishing Service



Responsibilities



Drive Upload



YouTube Upload



Playlist Assignment



Metadata



Notification



\---



\# 5. Processing Pipeline



Upload



↓



Validation



↓



Transcript



↓



Translation



↓



Voice



↓



QA



↓



Rendering



↓



Publishing



↓



Completed



\---



\# 6. Event Architecture



VideoUploaded



↓



JobCreated



↓



TranscriptReady



↓



TranslationReady



↓



VoiceReady



↓



RenderReady



↓



Published



↓



Completed



Each stage emits an event.



No stage directly controls another.



\---



\# 7. Queue Architecture



BullMQ



Queues



video-processing



translation



voice



render



publish



notification



Workers consume queues independently.



\---



\# 8. Database Responsibilities



PostgreSQL



Stores



Jobs



Configuration



Languages



Voice Profiles



Reports



Playlists



Users (future)



\---



\# 9. Cache Responsibilities



Redis



Stores



Job Queue



Temporary Cache



Translation Cache



Voice Cache



Rate Limits



\---



\# 10. Service Communication



REST



Internal APIs



Events



BullMQ



No service should directly access another service's database.



\---



\# 11. Deployment



Docker Compose



↓



Backend



↓



Worker



↓



Redis



↓



PostgreSQL



↓



n8n



↓



Future



Kubernetes



\---



\# 12. Security



OAuth



HTTPS



Environment Variables



Least Privilege



Audit Logs



No secrets committed.



\---



\# 13. Logging



Every request



Every job



Every stage



Every retry



Every API



Every provider



Every error



Correlation IDs



\---



\# 14. Scalability



Workers



Horizontal



Queues



Independent



Services



Stateless



Storage



Persistent



\---



\# 15. Provider Adapters



Translation



↓



Gemini Adapter



↓



Future Adapter



Voice



↓



ElevenLabs Adapter



↓



Future Adapter



Speech Recognition



↓



Google Adapter



↓



Future Adapter



\---



\# 16. Architecture Rules



Business logic never exists inside n8n.



Business logic never exists inside providers.



Providers are replaceable.



Everything configurable.



Everything restartable.



Everything logged.



\---



\# 17. Architecture Freeze



The following are frozen for Version 1.



NestJS



BullMQ



Redis



PostgreSQL



Docker



n8n



Provider Adapter Pattern



Queue Architecture



Event Driven Processing

