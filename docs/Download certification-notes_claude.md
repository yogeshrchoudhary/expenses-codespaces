## Unit 01: Introduction

- 4 decisions for every Claude interaction

  1.  Entry point

  2.  Capability features

  3.  Model selection

  4.  Context management

## Unit 02: Claude behaviour

- Generative AI expectations – 5 behavioural properties

  1.  Responses vary – same question twice can produce different results. This is because responses are based on ‘probability’ instead of ‘keyed DB search’

  2.  Confident tone is not a signal of accuracy – same tone/ fluency/ words used for both correct as well as incorrect responses

  3.  Context is budget – each session,

      - Has a working-memory limit

      - Summarizes as it reaches the limit

      - Details can be lost in the summary

      - Instructions given as the beginning of a 2-hour session may lose steam towards the end and those instructions may not be strictly followed by Claude

  4.  Knowledge has a training boundary

      - Training imparted to Claude models is based on data that may be relevant only to a certain date

      - Outside that date, Claude’s responses may not be accurate

      - This can be corrected by connecting to a current source, use a web search or turn on Research mode

      - Hence when relevance is important, verify the ‘source’

  5.  Configured procedures still produce varied outputs

      - You may set up skills to produce desired outputs, but results may still have slight variance, albeit lower

      - Configuring Claude does not eliminate the need to review the output

## Unit 03: Core entry points

- 4-Distinct Entry points – one interface but 4 different entry points

  1.  Chat

      - Default entry point

      - Memory + previous chat sessions carry context to new sessions

      - Useful for one-off questions, quick drafts, exploratory prompting and NON-REPETITIVE TASKS

      - Useful for any work that starts and ends in this session

      - NOT RECOMMENDED If you find yourself opening a chat and pasting background information from last week

  2.  Projects – persistent workspaces – used for recurring tasks, stable background context and consistent output format

      - Standing instructions – these tell Claude what it should know consistently for all conversations within a Project.

      - Knowledge base – reference documents, links, policies etc. which are uploaded to the Project once, so that Claude can use these for every conversation

      - Conversation history - Conversations within a project do not share context with each other, but they do share the projects common instructions and knowledge base

  3.  Artifacts

      - Deliverables and not conversation outputs

      - Can be draft documents, tables, reports, code

      - Appears outside the conversation window and can be edited

  4.  Research

      - Deep, multi-source synthesis

      - Web search possible, but needs to be enabled by owner or primary owner

      - Can search multiple sources, consolidate and synthesize the output

      - Useful for deep investigation

## Unit 04: Capability Layer

- Capability Layer - Skills and Code Execution (https://anthropic-partners.skilljar.com/path/claude-certified-associate-foundations/claude-platform-model-foundations/486586/scorm/150nrjj19ybs6)

  1.  Entry points = WHERE you work

  2.  Capability Layer = WHAT Claude can do within that entry point

  3.  For professional work, it may be necessary to extend Claude’s default text-generation behaviour. Claude’s default text-generation behaviour can be controlled using

      - **Skills:** This determines consistency

      - **Code execution:** for verified computation. This means Claude writes code, runs it, reads the output or errors, and uses this to answer your request. All of this happens in a sandbox using for example using ‘Python’ or ‘Bash’ scripts. This feature is called Code Execution

      - **Memory:** for continuity across sessions

  4.  Claude’s 4-layer model

      - What are the layers

        - Layer#1 Project: This is where you provide for **what** you want Claude to do

          - Background instructions

          - Specific standing instructions
        - Layer#2 Skills: This tells Claude, **how** a specific task should be executed **consistently**
        - Layer# 3: Code Execution: allows Claude to determine **when** the results should be correct
        - Layer# 4 Memory: Relevant **facts carried across** sessions

<!-- -->

- Each layer in Claude’s 4-layer model is ‘independent’ of the other

- One can use all layers, or any combination depending on what the task requires – for example a recurring workflow may require all 4 layers to be used

- One can even NOT use any of these for one-off querying tasks

5.  Skills & Code-execution
    - Skills:
      - Re-usable procedures
      - Anthropic provides built-in skills for creating, editing and analyzing documents – Excel, Word, PowerPoint and PDFs
      - __Custom skills__ can be added at account level for task-specific workflows
      - Skills DO NOT live inside a Project
      - Project has it’s own – Standing instructions & Knowledge Base
      - Skills tell Claude to follow a defined procedure for a task type – consistently inside or outside a project
      - TWO IMPORTANT POINTS
        - Skills reduce variance, but do not eliminate it. Review still required
        - Skills require Trust evaluation which it gets during a Session.
          - Before enabling a 3<sup>rd</sup> party skill, REVIEW what permissions it needs
          - Anthropic provide skills and Organisation defined skills are safer and lower risk

6.  Memory
    - Retains work related facts across sessions
    - Removes the need to re-enter the same context each time
    - Examples can be – roles, names of contributors, preferences to output format, standing constraints that apply across projects
    - Memory curation:
      - Memory is useful when it is actively curated
      - Memory that was relevant some time back may not be relevant since it was last reviewed
      - Plan to
        - Remove stored memory periodically – once per month for active users
        - Delete or update entries that no longer hold true
        - Stored set of memory should be focussed on information that genuinely recurs across sessions
    - Project Scoped memory
      - Keeps memory context separate for each project
      - Context from client A does not appear in sessions for Client B
      - Separate project set up for separate workstreams makes Memory to follow the same boundaries
    - Incognito mode
      - Keeps the Session out of Memory and Chat history
      - Applies to Stand-alone chats outside Projects
      - Useful for
        - Sensitive conversation
        - Exploratory work with confidential inputs that should not surface in History or Memory
      - Does not override an organisation’s underlying data retention
    - Importing memory
      - Importing memory from other AI-platforms was an experimental feature as of June 2026
      - Memory Import is documented for Free, Pro, Max and Team Plans but not for Enterprise plan
      - When automatic import is not enabled for an account,
        - the default fallback is to add Key Facts to Memory Manually.
        - Adding of Key Facts to Memory manually can be done via Memory Settings
        - This is instead of routing to a Project’s Knowledge base

7.  Standing instructions vs Knowledge base
    - __Standing instructions:__ Tells Claude the **HOW TO BEHAVE**
    - __Knowledge Base:__ Tells Claude **WHAT IT KNOWS**

## Unit 05: Choosing Models
1. Haiku:
    - Fastest and most efficient (in terms of cost)
    - when speed matters over quality
    - useful for high-volume work
    - when task types are structured for example
      - classification
      - formatting
      - straightforward summarization
2. Sonnet:
    - Balanced
    - 
3. Opus:
