# Skill Pack - 2026-12-13

Author: Aryanmouli Cherupalli

Fifty new skills, organised in five themed groups of ten. Built from current trends in multi agent workflows, MCP connectors, local inference, AI video, voice agents, live shopping, and AI search.


## Agent Workflows and Multi-Agent Systems

- `/swarm-task-planner` - Swarm Task Planner: Plans a swarm of small agents for one job, with task slices, shared state rules, and a merge step so parallel work does not collide.
- `/agent-debate-referee` - Agent Debate Referee: Runs a structured debate between two agent answers and picks a winner with scored reasons, keeping the losing points worth saving.
- `/agent-standup-summarizer` - Agent Standup Summarizer: Turns logs from several agents into a short standup summary with done, blocked, and next items per agent.
- `/workflow-branch-designer` - Workflow Branch Designer: Designs branching agent workflows with clear if then paths, fallbacks, and human gates at risky branches.
- `/agent-retry-policy-writer` - Agent Retry Policy Writer: Writes a retry policy for an agent step, with attempt limits, backoff, and a stop and escalate rule so loops cannot run forever.
- `/parallel-agent-coordinator` - Parallel Agent Coordinator: Coordinates agents working in parallel on shared files, with ownership zones and a conflict check before merging.
- `/agent-escalation-ladder` - Agent Escalation Ladder: Builds an escalation ladder for agent failures, from auto fix to human review, with triggers at each rung.
- `/agent-checkpoint-planner` - Agent Checkpoint Planner: Plans checkpoints in a long agent run so work can pause, resume, and be audited without restarting from zero.
- `/multi-agent-retro` - Multi Agent Retro: Runs a retrospective on a finished multi agent job, listing what worked, what wasted time, and one change for next time.
- `/agent-queue-triage` - Agent Queue Triage: Triages a queue of agent tasks by urgency, effort, and risk, and orders the queue with a reason per task.

## MCP and Developer Agent Tools

- `/mcp-server-scaffolder` - MCP Server Scaffolder: Scaffolds a plan for a new MCP server, with tools list, input schemas in words, auth needs, and test cases before coding.
- `/mcp-security-auditor` - MCP Security Auditor: Audits an MCP setup for over broad tool access, secret exposure, and missing approval gates, with fixes in priority order.
- `/chrome-devtools-mcp-guide` - Chrome DevTools MCP Guide: Plans how to use Chrome DevTools MCP style checks for a web app, covering performance, network, and console audits in order.
- `/local-model-router` - Local Model Router: Routes tasks between local on device models and cloud models by privacy, speed, and difficulty, using rules the user sets.
- `/harness-test-builder` - Harness Test Builder: Builds a small test harness for an agent, with repeatable cases, expected checks, and a pass threshold before release.
- `/context-diet-planner` - Context Diet Planner: Cuts wasted context in an agent run by ranking what to keep, summarise, or drop, without losing facts or instructions.
- `/model-benchmark-runner` - Model Benchmark Runner: Designs a fair benchmark run across models on the same tasks, with scoring rules fixed before results are seen.
- `/token-budget-alert` - Token Budget Alert: Sets token budget alerts for a project, with daily caps, warning points, and what to trim when a cap is hit.
- `/dev-agent-onboarding` - Dev Agent Onboarding: Writes an onboarding brief for a coding agent joining a repo, covering build commands, test rules, and off limits areas.
- `/mcp-connector-mapper` - MCP Connector Mapper: Maps which MCP connectors a workflow needs, what data each touches, and which can be removed to reduce risk.

## Creator AI Video and Social

- `/ai-video-dub-planner` - AI Video Dub Planner: Plans dubbing a video into other languages, with script timing, voice choice notes, and disclosure wording for AI voices.
- `/video-translation-localizer` - Video Translation Localizer: Localizes a video script for another culture, adapting idioms, units, and references while keeping the original meaning.
- `/live-commerce-host-coach` - Live Commerce Host Coach: Coaches a live shopping host with pacing, product talk tracks, and calm replies to tough live comments.
- `/scroll-stopper-opener` - Scroll Stopper Opener: Writes the first three seconds of a short video as an on screen line and spoken line pair, tested against the video topic.
- `/ai-broll-shot-list` - AI B Roll Shot List: Builds an AI b roll shot list for a video, with prompt wording per shot, duration, and where each shot sits in the edit.
- `/creator-dub-qa-checker` - Creator Dub QA Checker: Checks a dubbed video script for timing drift, untranslated lines, and meaning changes before publishing.
- `/vertical-video-reframer` - Vertical Video Reframer: Plans reframing a wide video to vertical, with subject tracking notes, safe zones for text, and crop choices per scene.
- `/podcast-clip-miner` - Podcast Clip Miner: Finds clip worthy moments in a podcast transcript, with timestamps, titles, and why each clip can stand alone.
- `/stream-highlight-reel-planner` - Stream Highlight Reel Planner: Plans a highlight reel from a long stream, picking moments, order, and captions without inventing moments not in the log.
- `/voiceover-pacing-editor` - Voiceover Pacing Editor: Edits a voiceover script for pacing, marking pauses, emphasis, and cuts so a 60 second read actually fits 60 seconds.

## AI Search, GEO and Business Growth

- `/zero-click-offer-designer` - Zero Click Offer Designer: Designs an offer that still converts when AI answers give the summary away, using a free check, tool, or sample as the next step.
- `/geo-topic-cluster-mapper` - GEO Topic Cluster Mapper: Maps a topic cluster for AI search, with a pillar answer and supporting questions that AI systems can cite.
- `/ai-search-visibility-log` - AI Search Visibility Log: Sets up a weekly visibility log for AI search, recording prompts tested, answers seen, and citations gained or lost.
- `/local-geo-landing-builder` - Local GEO Landing Builder: Outlines a local landing page built for AI search citation, with direct answers, service facts, and area proof the user supplies.
- `/brand-voice-for-ai-answers` - Brand Voice For AI Answers: Writes a short brand voice sheet so AI answers and generated copy describe a business in the same tone everywhere.
- `/search-intent-gap-finder` - Search Intent Gap Finder: Finds intent gaps in existing content, where a page answers the wrong question, and lists the missing pages to write.
- `/citation-source-builder` - Citation Source Builder: Builds a citable source page from facts the user supplies, with clear headings, dates, and a summary AI systems can quote.
- `/ai-shopping-feed-optimizer` - AI Shopping Feed Optimizer: Optimizes a product feed for AI shopping answers, checking titles, attributes, and price clarity without inventing product facts.
- `/review-to-content-converter` - Review To Content Converter: Turns real customer reviews the user supplies into content ideas and FAQ answers, quoting only what the reviews say.
- `/answer-first-page-rewriter` - Answer First Page Rewriter: Rewrites a page to lead with a direct answer, then proof, then detail, so AI search and busy readers both get the point fast.

## Everyday AI and Money Life Helpers

- `/home-voice-routine-builder` - Home Voice Routine Builder: Builds morning and evening voice routines for a home assistant, with spoken prompts, confirmations, and a quiet hours rule.
- `/local-inference-buying-guide` - Local Inference Buying Guide: Compares local AI hardware options from specs the user supplies, with a plain verdict on what each can run on device.
- `/ai-privacy-settings-auditor` - AI Privacy Settings Auditor: Audits AI app privacy settings with a checklist of data sharing, history, and training toggles to review, in plain language.
- `/daily-money-checkin-coach` - Daily Money Checkin Coach: Runs a two minute daily money check in, reviewing yesterday spending the user reports and setting one small action for today.
- `/voice-note-to-task-converter` - Voice Note To Task Converter: Converts a voice note transcript into tasks with owners and due dates only where the transcript states them.
- `/elder-voice-reminder-planner` - Elder Voice Reminder Planner: Plans spoken reminders for an older family member, with large print backup, simple wording, and a family check in step.
- `/travel-voice-translator-kit` - Travel Voice Translator Kit: Builds a travel voice translation kit with key phrases, pronunciation notes, and offline backup cards for a trip.
- `/bill-negotiation-script-writer` - Bill Negotiation Script Writer: Writes a polite bill negotiation script for a call, with opening, ask, fallback, and a note to confirm any saving in writing.
- `/on-device-ai-task-picker` - On Device AI Task Picker: Picks which everyday tasks to run on device for privacy and speed, and which need the cloud, with a reason per task.
- `/daily-skills-help-4` - Daily Skills Help 4: Lists every command in the 2026-12-13 fifty skill pack grouped by theme, with one line per skill, so the user can find the right skill fast.
