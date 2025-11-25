🏋️‍♂️ GYMASIOUS – Your Personal Workout Generator

-->GYMASIOUS is a fun and interactive React application that creates gym workouts tailored to the user.
  Just pick your workout style, choose the muscles you want to target, select your goal, and the app instantly generates a complete        workout for you — including reps, tempo, rest times, and exercise types.
  Think of it as your mini personal trainer built with React.


💡 What GYMASIOUS Does

-->Lets you choose the type of workout you want (individual, bro split, upper/lower, bodybuilder split).
  Allows you to lock onto specific muscle groups.
  Lets you define your fitness goal (strength, hypertrophy, endurance).
  Generates a full workout using smart logic.
  Ensures your workout includes proper compound and accessory movements.
  Shows reps, tempo, rest period, and detailed exercise descriptions.
  Works entirely on the browser — no backend needed.

  
🖥️ How It Looks & Works
  ⭐ Hero Section
      A clean introductory screen welcoming the user with a “Begin” button.
  ⭐ Workout Generator
      A 3-step flow:
        Pick your training style
        Choose your target muscles
        Select your goal
        Press Formulate → instant workout
  ⭐ Workout Output
    Shows a list of exercises with:
      Exercise name
      Description
      Target muscles
      Equipment (if required)
      Tempo
      Number of reps / duration
      Rest time
      Everything is neatly organized into cards.

      
🧩 Tech & Project Structure

src/
├── assets/
│   └── react.svg
│
├── components/
│   ├── Hero.jsx
│   ├── Generator.jsx
│   ├── Workout.jsx
│   ├── ExerciseCard.jsx
│   ├── Button.jsx
│   └── SectionWrapper.jsx
│
├── utils/
│   ├── functions.js     ← workout generation logic
│   └── swoldier.js      ← exercise database & training schemes
│
├── App.jsx
└── index.css
⚙️ How the Workout Generator Actually Works
  Inside functions.js, the app uses:
    A large set of exercises with variants
    Muscle–exercise mapping
    Goal-based schemes (rep ranges, ratios, rest times)
    Compound vs accessory classification
    Randomization + filtering
    Tempo selection
    Duplicate prevention
    This creates a balanced and proper workout every time.

    
🚀 Running the Project
  git clone https://github.com/tejeshneelam/GYMASIOUS.git
  cd GYMASIOUS
  npm install
  npm run dev
Build production files:
  npm run build
🎯 Future Enhancements
  Add workout history
  Add exercise GIFs or animations
  Add “equipment filter”
  User login + saved programs
  Create PDFs of the workouts
