# The Absurdity Button

## What It Does
A simple web app with a big red button. Press the button and it generates random absurd content—could be a fake product idea, a ridiculous band name, an absurd startup pitch, a made-up conspiracy theory, or other forms of nonsense. Every press generates something new and completely ridiculous.

## Who It's For
You. Personal entertainment, creative inspiration, or just something to press when you need a laugh.

## Core Features
- **Big Red Button**: The main UI element—large, prominent, begging to be pressed
- **Random Absurd Content Generation**: Uses AI to generate content from multiple categories:
  - Fake product ideas (e.g., "Solar-powered flashlight")
  - Band names (e.g., "The Existential Breadsticks")
  - Startup pitches (e.g., "It's like Uber, but for houseplants")
  - Conspiracy theories (e.g., "Pigeons are actually tiny dinosaurs in disguise")
  - Other forms of absurdity as appropriate
- **Display Area**: Shows the generated content clearly on screen after button press
- **Generate New Content**: Press the button again to get a new piece of absurdity

## User Flow
1. User opens the app
2. User sees a big red button in the center of the screen
3. User presses the button
4. AI generates a random absurd piece of content from one of the categories
5. The content appears on screen below (or near) the button
6. User can press the button again for more absurdity
7. Repeat forever

## Data
No data storage needed. Each button press generates fresh content. Nothing is saved between sessions.

## External Services / APIs
**AI API** (Claude API or OpenAI):
- Used to generate the absurd content
- We'll send a prompt asking for random absurd content from various categories
- The API returns creative, unique text each time
- We'll need an API key (obtained by signing up with the service)
- API calls happen when the button is pressed

## Out of Scope (For Now)
- Sharing generated content (no tweet button, copy button, etc.)
- Saving favorite generations
- Multiple buttons or categories to choose from
- User accounts or login
- History of past generations
- Voting or rating system
- Sound effects or animations (beyond simple UI feedback)

Keep it simple. Button. Absurdity. Done.
