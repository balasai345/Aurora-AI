\# Aurora AI



Version: 1.0



Status: Draft



\---



\# Executive Summary



Aurora AI is an autonomous multilingual educational content localization platform.



It transforms a single English NotebookLM lecture into multiple localized educational videos while preserving the original visuals.



The platform automates the complete workflow from ingestion to publishing.



\---



\# Vision



One Upload.



Many Languages.



Zero Manual Work.



\---



\# Mission



Enable educators to publish educational content worldwide without recording the same lecture multiple times.



\---



\# Problem



Today's workflow requires:



NotebookLM



↓



Download MP4



↓



Translate



↓



Hire Voice Artist



↓



Edit Video



↓



Upload to YouTube



↓



Repeat



This process is slow, expensive and difficult to scale.



\---



\# Solution



Aurora AI automates



• Speech Recognition



• Translation



• Human Voice Generation



• Subtitle Generation



• Rendering



• Google Drive Organization



• YouTube Publishing



• Notifications



\---



\# Core Principles



1\. Preserve NotebookLM visuals.



2\. Replace only narration and subtitles.



3\. Programming keywords remain English.



4\. Human quality voice.



5\. Educational clarity over literal translation.



6\. Every workflow is restartable.



7\. Providers are replaceable.



8\. Everything configurable.



\---



\# Supported Languages



Source



English



Targets



Telish



Hindi



Tamil



Kannada



Malayalam



Marathi



Bengali



Gujarati



Punjabi



Odia



Urdu



Spanish



\---



\# High Level Workflow



NotebookLM



↓



Google Drive Input



↓



Aurora Core



↓



Translation



↓



Voice



↓



Rendering



↓



Google Drive Output



↓



YouTube Upload



↓



Notification



\---



\# Technology Stack



Backend



NestJS



Workflow



n8n



Queue



BullMQ



Database



PostgreSQL



Cache



Redis



Speech Recognition



Google Speech-to-Text



Translation



Gemini



Voice



Provider Adapter (ElevenLabs / Gemini TTS)



Rendering



FFmpeg



Containerization



Docker



\---



\# Architecture Philosophy



Aurora follows



Clean Architecture



Event Driven Design



Modular Services



Provider Adapters



Configuration First



\---



\# Long Term Vision



Aurora becomes an AI Operations Platform capable of



• Course Localization



• Automatic Publishing



• AI Quality Review



• Analytics



• SaaS Deployment



• Team Collaboration



\---



\# Repository



The repository follows a pnpm monorepo architecture.



apps/



packages/



services/



workflows/



docs/



tests/



infrastructure/



\---



\# Current Phase



Sprint 0



Developer Platform



No AI implementation yet.



