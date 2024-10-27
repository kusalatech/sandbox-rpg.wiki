Components:

* Game Aspects  
  * Sandbox, Avatar/Interaction with simulated world  
    * Low-fidelity graphics (8 or 16 bit)  
      * Possible view options  
        * Billboarded 2.5D?  
        * Top-down 2D  
        * Sidescrolling 2D  
  * Current day/modern-age, another planet/parallel reality  
  * Initially, history is pre-defined at the start of the modern-age simulation  
    * Later, we can either allow the simulation to progress from human genesis or generate history (through experience).  
      * History markup language to represent history state  
        * Parser for HML  
  * General goal for players, in terms of themes  
    * Needs refinement, but something along the lines of, “Spirituality, at its core, is about self-awareness, purpose, and inter-connectedness to a greater force or consciousness. Technology, on the other hand, is a tool for creating, connecting, and simplifying life. We merge the two, helping players discover their passions while realizing their dreams.”  
      * User interface feedback, audio cues, in-game character or world feedback, impacting the simulation  
        * Detect/Collect purpose/evaluate over time  
        * Responses based on  
          * Cause/Effect  
          * Intention/Reality  
            * Based on decisions in game  
        * Snapping in experiences based on the collected responses towards goals/purpose  
        * AI is going to be essential for this component  
    * How do you define life purpose  
      * How do you know, when you have discovered it  
      * In terms of the game, how do you choose that purpose or to what degree is that purpose revealed to you  
        * [https://en.wikipedia.org/wiki/Ikigai](https://en.wikipedia.org/wiki/Ikigai)

* Tech Stack  
  * Godot  
    * GDScript with C/C++/Rust-extensions for core and/or performance-intensive components  
  * Ink ([https://www.inklestudios.com/ink/](https://www.inklestudios.com/ink/))  
    * Databank-driven snapped-in POIs and conversations  
  * Generative AI (conversation and aids to simulation)  
    * RAG  
      * Elasticsearch  
    * Persona DB  
      * [https://arxiv.org/html/2402.11060v2](https://arxiv.org/html/2402.11060v2)  
    * Cost  
      * User supplied API key  
      * Looking into if we can get funding from 1-2 large investors rather than being player (or developer) funded.  
  * Enhancement Peripheral Tech  
    * Biofeedback  
      * EEG (Muse)  
    * User interface feedback, audio cues  
* Simulating systems  
  * Philosophy  
    * Emergent leadership structures  
      * Governments  
      * Dynamics of Power  
    * Spiritual Beliefs  
      * Karma  
      * Mindfulness  
        * Buddhist practices  
          * Satipattana (four foundations of mindfulness)  
          * Anapanasati (Mindfulness of Breath)  
          * Four Noble Truths  
          * Different Traditions  
            * Mahayana  
            * … ( 2 other branches)  
          * Eastern vs Western Philosophies  
  * Human biology  
    * Heredity  
    * Reproduction  
    * DNA/RNA  
  * Human Psychology  
    * Memory  
      * History  
        * Immediate  
        * Recent (1-2 months, for example)  
        * Ancient, as taught  
  * Economic  
  * Climate  
    * Weather  
  * Many others…  
* Data driven

Concerns/Risks:

* Unrealistic environment  
  * Has to be grounded in history, human conditioning, etc.  
  * "The more you simulate the human experience, the more realistic the outcome of the simulation is."