# SERRA — Socially Intelligent Greenhouse Robot

A proof-of-concept service robot for an agricultural greenhouse, combining Human-Robot
Interaction and Behavior-Based Robotics on a TIAGo platform within ROS. SERRA holds a
voice conversation, remembers the people it works with, and turns natural language
intent into autonomous navigation and manipulation.

Academic project, Sapienza University of Rome.

[Full video demo](https://youtu.be/l7ukYCjp6aw)

<p align="center">
  <img src="media/serra_navigation.gif" width="800" alt="TIAGo autonomously navigating the greenhouse (2× speed)">
  <br><em>TIAGo autonomously navigating the greenhouse (2× speed)</em>
</p>

## The problem

A robot sharing a workspace with people cannot just execute rigid commands. It has to
interpret natural language, adapt its tone and behavior to the specific person in front
of it, and translate intent into physical action — while remembering enough context that
the second conversation is not identical to the first.

## Approach

- **LLM dialogue layer.** Natural language understanding and dialogue generation are
  handled by an LLM, rather than a fixed intent grammar, so the robot copes with phrasing
  it has not seen before.
- **Persistent knowledge graph.** A knowledge graph, persisted between sessions, serves
  as short- and long-term memory: who the users are, their roles, and the history of
  interactions with each of them.
- **Dynamic persona generation.** The robot's persona is assembled at runtime from the
  user profile. Formality, tone and — notably — how proactive the robot is are all
  modulated by the recorded relationship level with that specific user, so a familiar
  colleague and a first-time visitor get measurably different behavior.
- **Voice-first interface.** Speech input is transcribed with Whisper and handled
  defensively, since a greenhouse is a noisy place to hold a conversation.
- **Declarative task modeling.** Complex behaviors are triggered from natural language
  commands through declarative task descriptions rather than hard-coded command routing.

## Repository contents

| File | Description |
|---|---|
| `main_controller.py` | Central orchestration: perception, dialogue and action loop |
| `llm_manager.py` | LLM interaction, prompt assembly and dynamic persona generation |
| `whisper_manager.py` | Speech-to-text input via Whisper |
| `speech_manager.py` | Speech synthesis and audio output |
| `environment_publisher.py` | Publishes environmental/sensor state into ROS |
| `knowledge_graph.json` | Persisted knowledge graph: users, roles, interaction history |
| `SERRA Report.pdf` | Full project report |

## Platform

TIAGo (PAL Robotics) — a mobile base with a manipulator arm — running under ROS. The
demos shown in the video are executed in a simulated greenhouse environment.

## Stack

ROS · TIAGo · LLM for dialogue and intent · knowledge graph · Whisper (ASR) · Python
