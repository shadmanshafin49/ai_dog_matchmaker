# 🐶 AI Dog Matchmaker  
### An AI-powered chatbot that recommends your top 3 ideal dog breeds

This project builds a conversational AI assistant — **Barkley**, the Dog Matchmaker — who learns about your lifestyle and recommends the best real-world dog breeds for you.

Barkley uses:
- Natural language conversation
- Intelligent preference extraction
- AKC breed trait data (energy, shedding, trainability, kid-friendliness, etc.)
- A weighted compatibility scoring algorithm
- A Gradio chatbot interface with image display

This notebook was submitted for the **DataCamp DataLab AI Competition**.

## 🔍 Executive Summary

This project delivers:

### ✔ A Natural Chatbot  
Barkley asks for your activity level, home space, allergies, time for training, and lifestyle.  
He adapts dynamically based on your answers.

### ✔ A Data-Driven Matching System  
The model uses AKC dog breed trait data and a weighted scoring algorithm to compare your preferences to 120+ breeds.

### ✔ Top 3 Personalized Recommendations  
Each breed includes:
- Key traits (1–5)
- Why it matches your lifestyle
- What to expect as an owner
- Images from the Dog-Breeds-Dataset
- A social-media-ready caption

### ✔ Fully Interactive  
The chatbot is deployed inside the notebook using **Gradio**.

## 📦 Datasets Used

### 1. AKC Breed Traits
Includes numeric scores (1–5) for:
- Energy Level
- Shedding Level
- Trainability Level
- Good With Young Children
- Barking Level
- Adaptability Level
- Grooming Frequency
- Mental Stimulation Needs

### 2. Dog-Breeds-Dataset (GitHub: AtharvaTaras)
Contains real dog images in folders organized by breed.

These datasets allow for **quantitative comparison + visual presentation**.

## 🧠 Methodology

### 1. Preference Extraction
Barkley asks for:
- Activity level (1–5)
- Home type (apartment / small house / large house)
- Presence of kids
- Allergies
- Time for training (1–5)
- Shedding tolerance (1–5)

Free-text responses are interpreted using keyword NLP.

---

### 2. Trait–Preference Mapping
Each preference influences breed traits:

| User Preference | Breed Trait |
|-----------------|-------------|
| Activity | Energy Level |
| Allergies | Shedding Level |
| Kids | Good With Children |
| Home | Adaptability, Barking, Energy |
| Training time | Trainability |
| Grooming tolerance | Grooming Frequency |

---

### 3. Compatibility Scoring
For each breed:
Similarity = 1 - |user_pref - breed_trait| / 5
Final Score = Weighted average of similarities


Weights prioritize real adoption concerns:
- High: Activity, Allergies, Kids, Trainability  
- Medium: Home type, Shedding  
- Low: Grooming, Mental stimulation  

---

### 4. Output
- Rank breeds by score  
- Display top 3  
- Generate explanations  
- Show breed images  
- Provide a social media caption

## 📊 Exploratory Data Analysis

Below we visualize the distribution of key breed traits and correlations between them.  
Understanding the spread of traits is essential for reliable matching.

## 💬 Chatbot System Overview

The chatbot works as a **finite state machine**:

### 1. Intro  
Greets the user and requests lifestyle details.

### 2. Preference Extraction  
Asks questions only for missing data.

### 3. Scoring & Matching  
Computes compatibility and ranks all dog breeds.

### 4. Recommendation Delivery  
Shows:
- Profile summary
- Top 3 matches
- Explanations
- Breed images
- Social caption

### 5. Restart  
User can start a new session anytime using the restart button.

## 🧪 How to Use This Chatbot

1. Scroll to the Gradio app at the bottom.
2. Start the chat by describing your lifestyle.
3. Answer Barkley’s follow-up questions (1–5 or yes/no).
4. Get your top 3 dog breed matches with images and detailed explanations.
5. Use the "Restart conversation" button to begin again.

## 🏁 Conclusion

This project demonstrates how conversational AI can be combined with data analysis to recommend dog breeds based on personality and lifestyle.  
It integrates:

- NLP preference extraction  
- AKC trait datasets  
- Compatibility scoring  
- Gradio interface  
- Data visualization  
- Image galleries  

The result is a playful yet informative experience powered by real data.

### 🚀 Future Enhancements
- Embedding-based free-text interpretation  
- Voice-controlled chatbot  
- Breed detection from dog images  
- Real-time adoption matching with shelters  

Barkley is ready for real users — and scalable for future improvements.

