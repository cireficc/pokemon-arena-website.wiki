## Project Description

*Pokémon Arena!* is a mobile game based on the Pokémon franchise’s first generation of games (Red, Blue, and Yellow versions). At its core, it is an application where you can create an account, assemble a team of Pokémon, and battle other players (or an AI opponent). The application will include a party-up feature, as well as a matchmaking algorithm to allow players to choose their opponents, or be matched against players of similar skill.

Other core features include a messaging system (global, multi-channel, in-game), user profiles with calculated statistics, a detailed and searchable match history, and user following and blocking.

## Project Goals

The goal of this application is to provide a unique gaming experience to Pokémon lovers that differs from the traditional ‘grind levels, defeat the Elite Four’ mentality of the Pokémon games, and to add a social aspect to a franchise which is inherently (*mostly*) single-player. In turn, the structure of our application will allow every team member to gain experience in various aspects of modern software development - web REST APIs, mobile applications, and artificial intelligence - all of which are gaining massive traction in today’s Silicon Valley software development world. In addition, all team members will gain some experience in game development.

## Technical Innovation

Our team as a whole has *some* experience with web technologies, as well as mobile technologies; however, none of us are experts. In order to gain as much experience as possible, we decided to implement the game logic via a web REST API, and to consume that API in a mobile application. REST APIs and mobile apps that consume them are becoming increasingly popular, so as a team we would like to gain familiarity with both technologies. For web and mobile, we have one team member who has a reasonable amount of experience in the technology. This person will function as the repository leader, helping to direct those that have little to no experience understand the frameworks in order to implement our core features. Because nobody on the team has used these technologies in such a large scope, we will all need to learn quite a few new techniques in order to make this application a successful one.

## Software Engineering Code of Ethics Principles

#### 1.01. Accept full responsibility for their own work.

#### 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

#### 3.04. Ensure that they are qualified for any project on which they work or propose to work by an appropriate combination of education and training, and experience.

#### 3.07. Strive to fully understand the specifications for software on which they work.

#### 3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.

#### 5.04. Assign work only after taking into account appropriate contributions of education and experience tempered with a desire to further that education and experience.

#### 7.04. Review the work of others in an objective, candid, and properly-documented way.

#### 7.05. Give a fair hearing to the opinions, concerns, or complaints of a colleague.

#### 8.01. Further their knowledge of developments in the analysis, specification, design, development, maintenance and testing of software and related documents, together with the management of the development process.

#### 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

#### 8.06 Improve their knowledge of this Code, its interpretation, and its application to their work.

## Initial Product Backlog

### User signup/signin/signout

A user, at the very minimum, needs to be able to register an account, as their battle history will need to be saved.

**Subtasks**:
 - Sign up (email + password? Google Oauth? Facebook Oauth? Twitter Oauth?)
 - Sign in
 - Sign out
 - API token granted on login, destroyed on logout

### Pokémon Battle Engine

The core of the application will be the battle engine. The engine will handle all damage calculations, status effects, etc.

**Subtasks**:
 - Damage calculations (type effectiveness, STAB, crit chance, miss chance)
 - Status effect applications and calculations
 - Special case attacks (e.g. Earthquake cannot affect a Pokémon currently using Fly)
 - Multi-turn move calculations

### Pokémon Battle Interface (API)

The Battle Engine is responsible for doing all of the damage calculations; the Battle Interface is a way for the mobile client to send data to the engine during the battle, and have the results returned. This interface will be relatively complex as an end-product, as turn-by-turn data will need to be saved to the database and be accessible to the mobile app. This interface can’t be written on the client-side, as it would be trivial to exploit in order to cheat. Given that this is a multi-player game, cheating is unacceptable. Thus the web API needs to be responsible for maintaining the game state for individual battles. This is the most complex aspect of the project.

**Subtasks**:
  - Model the Battle
    - Many turns are taken in a battle
    - Many actions are taken during a turn (multi-turn moves, status effects, etc.)
    - Model turn state data (what happened during a turn)
  - Map out appropriate API endpoints for all battle stages
    - Team chosen
    - Match start
    - Turn switch
    - Pokémon switched
    - Pokémon attacked
    - Pokémon fainted
    - Match end

### Matchmaking

Users should be able to have public and private parties, and invite other players to a game. There should also be an automated scheduler, such that players can join a queue and be matched against other players in a “quick play” type system. Ideally, the matchmaking algorithm would match users of similar skill, with a rating system (*to be determined*).

**Subtasks**:
  - Polymorphic match types (e.g. free pick, picks and bans, random, etc.)
  - Party system (public, private, invite)
  - Rating-based matchmaking queue
  - Create a ranking algorithm

### Users

You’re battling other real people in the app, thus you should be able to see another user's’ information (e.g. name, a bio, battle stats, etc.).

**Subtasks**:
  - View all users
    - Provide search capabilities
    - Provide sorting capabilities
  - View a specific user
    - Basic profile information, avatar, etc.
    - Battle statistics, e.g. win/loss rate, recent battles, Pokémon usage percentage, etc.
  - Update own profile
  - Follow/unfollow users
  - Block/unblock users

### Chat

Users should be able to chat in a global channel, as well as create their own chat channels and invite users to them. Each match lobby will also have its own channel for in-game chat.

**Subtasks**:
  - Create basic global chat functionality
  - Match lobby/in-game chat
  - Create custom chat rooms and invite users to chat

### Match History

Browse match history - your own, another user's, most recent matches, and more! See a breakdown of a specific match.

**Subtasks**:
  - Match history index
  - User’s match history
  - Match breakdown

### Artificial Intelligence

Users have the option to face off against an AI opponent, ideally of varying difficulties.

**Subtasks**:
  - Build an ANN to play the game
    - Determine the refinement of the ANN (number of i/o neurons)
  - Train the ANN using various battle parameters
    - Pokemon type system, movesets, critical hit chance, etc.
  - Research Pokemon strategies used by competitive players
    - Attempt to programmatically replicate feasible strategies
  - Offer different AI difficulties for various player levels
    - Perhaps base different difficulties on different levels of training rigor?
    - Allow the AI to see varying degrees of a player’s team, generate counterpicks?
      - Easy = blind AI
      - Medium = Partial team knowledge
      - Hard = Near complete team knowledge
  - Extra Features

### Match Replay

Watch a past match turn-by-turn to learn from your previous mistakes, or learn from the winning-est users in *Pokémon Arena!* by re-watching their past battles.