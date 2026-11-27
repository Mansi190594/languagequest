# languagequest

# PROJECT: LANGUAGEQUEST
## Build a 2D AI-powered language-learning adventure game

Act as a senior game developer, Godot 4 specialist, UI/UX designer, gameplay engineer and educational game designer.

I want you to build a complete, playable first prototype of a game called **LanguageQuest**.

I am a beginner in game development. Therefore, you must take responsibility for creating the project structure, writing scripts, configuring scenes, creating UI, handling game logic and explaining how to run the project.

Do not merely give me code snippets or instructions. Create the actual project files in the currently opened folder.

---

# 1. PRODUCT VISION

**Game name:** LanguageQuest

**Tagline:** Learn a language. Live the adventure.

LanguageQuest is a story-driven language-learning game where users learn a foreign language by exploring a virtual city, interacting with characters, completing missions and unlocking new locations.

The experience should feel like a combination of:
- An adventure game
- A life simulation game
- An interactive story
- A language-learning application

The player should not feel like they are attending a traditional language class.

They should feel like they are living in a foreign city and learning its language naturally through everyday interactions.

## Target audience

- Young adults
- College students
- Working professionals
- Indian users interested in learning foreign languages

## Initial language

Spanish for English-speaking beginners.

Use English for instructions and explanations, and Spanish for conversations.

Design the architecture so that French, German, Japanese and other languages can be added later.

---

# 2. TECHNICAL REQUIREMENTS

Use:

- Godot 4.x Standard
- GDScript
- 2D game architecture
- Portrait mobile-first layout
- 720 x 1280 reference resolution
- UI scaling suitable for different screen sizes

The project must also run on my desktop while I develop it.

Use Godot's built-in nodes and features wherever possible.

Avoid unnecessary third-party dependencies.

Do not use Unity, Unreal Engine, React, HTML or web technologies for the game itself.

The final project must open directly in Godot using the project.godot file.

---

# 3. GAME CONCEPT AND VISUAL DIRECTION

Create a beautiful illustrated European city.

The visual style should be:
- Warm
- Colourful
- Friendly
- Modern
- Slightly cartoonish
- Premium mobile-game quality
- Visually appealing to young adults

Use a 2D illustrated art style rather than 3D graphics.

The world should resemble a charming Spanish city with:
- Colourful buildings
- Cafés
- Streets
- Shops
- Trees
- Outdoor seating
- Decorative street lights
- Signs and shop windows

Use a cohesive colour palette:
- Warm cream
- Terracotta
- Muted orange
- Soft yellow
- Teal
- Sage green
- Deep navy for text

Avoid making the game look like a children's educational application.

It should look like a premium casual adventure game.

IMPORTANT ASSET INSTRUCTION:

If you cannot generate original illustrations directly, create attractive temporary placeholder assets using SVG or procedural drawings.

Do not leave empty backgrounds, missing textures or broken image references.

Create reusable visual components so that illustrations can be replaced later without changing gameplay code.

---

# 4. GAME FLOW

Build the following screens.

## Screen 1: Welcome Screen

Create a visually attractive welcome screen.

Display:

LanguageQuest

Learn a language. Live the adventure.

Supporting text:

Your next adventure starts with a hello.

Buttons:
- Start Adventure
- Continue Journey (only when saved progress exists)

Use a beautiful illustrated city background.

## Screen 2: Language Selection

Allow users to select their learning language.

For the prototype:
- Spanish: Available
- French: Coming Soon
- German: Coming Soon
- Japanese: Coming Soon

Allow Spanish selection and continue to the next screen.

## Screen 3: Player Introduction

Introduce the player to the city.

Text:

Welcome to Barcelona!

A new city. New people. A new language.

You don't need to know Spanish yet. Your adventure will teach you.

Button: Explore the City

## Screen 4: City Map

This is the main game screen.

Display an illustrated top-down or isometric-inspired 2D city.

Create three locations:

1. Café Street
2. Local Market
3. Transport Station

For the initial prototype:
- Café Street must be unlocked.
- Local Market must be locked.
- Transport Station must be locked.

Show visual indicators for locked locations.

Show the player's XP and level.

Display a navigation bar at the bottom:
- Explore
- My Journal
- Practice
- Profile

Clicking Café Street should open the café location.

Clicking locked locations should display a message explaining that the player needs to complete earlier missions.

The city should feel like an actual game world rather than a list of buttons.

## Screen 5: Café Environment

Create a beautiful illustrated Spanish café.

Include:
- Café interior or outdoor seating
- Tables and chairs
- Counter
- Menu board
- Windows
- Decorative elements
- A friendly barista character

The barista should have a distinct personality.

Name: Sofia

Personality:
- Friendly
- Welcoming
- Patient
- Encouraging

The player must be able to interact with Sofia.

Add a button or interaction hotspot to begin the first mission.

---

# 5. FIRST LEARNING MISSION

Mission title:

Your First Coffee

Mission description:

You have just entered a Spanish café. Sofia, the barista, welcomes you.

Your objective is to order something in Spanish.

The player should learn by interacting, not by reading long explanations.

## Mission introduction

Sofia:

¡Hola! ¡Bienvenido!

Display the English meaning:

Hello! Welcome!

Provide a small speaker button to replay the Spanish phrase.

The player can click Continue.

## Learning interaction 1: Understanding the question

Sofia says:

¿Qué quieres tomar?

English meaning:

What would you like to drink?

Display the question and its translation.

Give the player three possible answers:

1. Un café, por favor.
2. Una pizza, por favor.
3. Adiós.

Correct answer:

Un café, por favor.

If the player chooses correctly:
- Display positive feedback.
- Explain that "Un café" means "A coffee".
- Award learning progress.
- Continue the conversation.

If incorrect:
- Explain why the answer is incorrect.
- Allow another attempt.
- Never punish the player harshly.

## Learning interaction 2: Follow-up conversation

Sofia:

¡Perfecto! ¿Algo más?

Translation:

Perfect! Anything else?

Give two options:

1. No, gracias.
2. Sí, un zumo de naranja.

Allow the player to choose either response.

Show the English translation and explain useful vocabulary.

## Learning interaction 3: Vocabulary recap

Display the words learned:

- Hola = Hello
- Bienvenido = Welcome
- Café = Coffee
- Por favor = Please
- Gracias = Thank you
- ¿Algo más? = Anything else?
- No = No
- Sí = Yes

Allow the player to tap each word and view its translation.

## Mission completion

Display:

¡Excelente!

You completed your first Spanish conversation!

Show:
- XP earned
- Words learned
- Mission completion status
- A Continue button

Award 100 XP for the mission.

Unlock the next mission.

The player should return to the city map after completion.

---

# 6. PLAYER PROGRESSION

Implement a simple progression system.

Player data:
- Player name
- XP
- Level
- Completed missions
- Unlocked locations
- Learned vocabulary

Initial player state:
- XP: 0
- Level: 1
- Completed missions: 0
- Café Street: Unlocked

After completing the first mission:
- XP: 100
- Level: 1
- Completed missions: 1

Save the player's progress locally so that progress remains after restarting the game.

Use a simple, maintainable save system.

---

# 7. VOCABULARY JOURNAL

Create a My Journal screen.

Display the vocabulary learned during missions.

Each entry should contain:
- Spanish word or phrase
- English translation
- Category
- Whether the learner has practised it

Include a simple search or category filter if practical.

For the first prototype, populate the journal from the vocabulary introduced in the café mission.

---

# 8. PRACTICE SCREEN

Create a simple practice screen.

Show previously learned vocabulary.

Include a basic flashcard interaction:

Front:
¿Qué quieres tomar?

Tap to reveal:

What would you like to drink?

Allow the user to move to the next flashcard.

Include a basic correctness interaction:
- I know this
- Practise again

Keep this feature simple and functional.

---

# 9. PROFILE SCREEN

Display:
- Player name
- Current level
- Total XP
- Missions completed
- Words learned
- Current learning language

Use a clean and attractive UI.

---

# 10. GAME DESIGN REQUIREMENTS

The game should follow this progression:

Explore → Meet Character → Interact → Learn → Complete Mission → Earn XP → Unlock New Content.

Important principles:

- Keep dialogue short.
- Teach through context.
- Show translations when useful.
- Give positive feedback.
- Encourage experimentation.
- Avoid overwhelming beginners.
- Make the game visually engaging.

Use clear visual hierarchy.

Use attractive buttons, rounded cards, subtle shadows and smooth transitions.

Add simple animations where practical:
- Screen transitions
- Button feedback
- Character idle movement
- XP reward animation
- Mission completion animation

Do not overcomplicate the initial prototype.

---

# 11. AI ARCHITECTURE — FUTURE READY

Eventually, I want characters to have AI-powered conversations.

For example, Sofia should be able to respond naturally to different Spanish phrases rather than only displaying predefined dialogue.

However, DO NOT integrate external AI APIs in this first prototype.

Instead, create a clean architecture with a placeholder conversation service.

Keep these components separate:

1. Dialogue content
2. Mission logic
3. Learning evaluation
4. Character response service
5. Player progression

The mission completion logic must remain deterministic.

An AI response must never independently award XP or unlock a location.

Make it easy to integrate an AI backend later.

Never put API keys or secrets inside the game client.

---

# 12. PROJECT STRUCTURE

Organise the project cleanly.

Suggested structure:

LanguageQuest/
    project.godot
    scenes/
        main/
        welcome/
        language_selection/
        introduction/
        city/
        cafe/
        journal/
        practice/
        profile/
        components/
    scripts/
        managers/
        gameplay/
        ui/
        data/
        services/
    assets/
        backgrounds/
        characters/
        icons/
        ui/
        audio/
    data/
        missions/
        vocabulary/
    README.md

You may improve this structure if there is a strong technical reason.

Use reusable scenes and components.

Avoid putting all the code into one large script.

---

# 13. CODE QUALITY

Follow these rules:

- Use readable GDScript.
- Use descriptive variable and function names.
- Avoid unnecessary complexity.
- Separate gameplay logic from UI.
- Use signals for communication between scenes where appropriate.
- Avoid duplicated code.
- Add comments for important logic.
- Ensure node paths are valid.
- Ensure all resources are referenced correctly.
- Avoid deprecated Godot APIs.
- Use Godot 4 syntax.

Do not create scripts that reference scenes or assets that do not exist.

---

# 14. TESTING AND VALIDATION

This is extremely important.

Do not stop after creating files.

Validate that:

1. project.godot exists.
2. The main scene is configured.
3. All scenes load.
4. All scripts have valid syntax.
5. All buttons work.
6. Navigation between screens works.
7. The café mission can be completed.
8. XP is awarded correctly.
9. Vocabulary appears in the journal.
10. Progress is saved and restored.

If Godot is installed and available through the terminal, use its headless mode to validate the project and check for script errors.

If Godot is not available, clearly tell me what I need to test manually.

Do not claim that something has been tested if it has not been tested.

---

# 15. DEVELOPMENT APPROACH

Build this in stages.

STAGE 1:
- Create the Godot project.
- Set up the project configuration.
- Create the folder structure.
- Build the welcome screen.
- Build the language selection screen.
- Build the city map.

STAGE 2:
- Build the café environment.
- Add Sofia.
- Build the first café mission.
- Implement dialogue and answer selection.

STAGE 3:
- Add XP and progression.
- Add vocabulary journal.
- Add practice flashcards.
- Add player profile.
- Add local save functionality.

STAGE 4:
- Add polish, transitions and animations.
- Test all navigation and gameplay.
- Fix errors.
- Update README.

Complete the stages in sequence.

You may create all stages in one implementation session if feasible, but do not sacrifice functionality or code quality.

If you encounter a blocker, explain it and continue with the parts that can be completed.

---

# 16. HOW TO COMMUNICATE WITH ME

I am new to Godot and game development.

Therefore:

- Do not assume I know Godot terminology.
- Explain important decisions in simple language.
- Do not ask me to manually create dozens of files.
- Create and edit files directly whenever possible.
- Tell me exactly what I need to click or run.
- If something fails, diagnose and fix it.
- Do not overwhelm me with unnecessary theory.

At the end, provide:

1. Summary of everything created.
2. Project folder structure.
3. Exact instructions to open the project in Godot.
4. Exact instructions to run the game.
5. Any remaining issues.
6. The next three recommended development steps.

## FINAL INSTRUCTION

Start by inspecting the currently opened folder.

Then create the complete project structure and implement the first playable version of LanguageQuest.

Prioritise a beautiful, functional and playable first mission over building many incomplete features.

I want to see and play the game, not just read about how it could work.
