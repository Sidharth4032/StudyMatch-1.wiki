

Function: **findStudyMatches**

    Functionality: This function is the entry point for finding suitable study partners. It first retrieves the profile data of the requesting student, including their subject interests, skill levels, and availability for study sessions.
    Algorithm Flow: The function then fetches profiles of all other registered students from the database. It iterates over these profiles and employs the calculateMatchScore function for each potential match. After computing match scores, it sorts the potential matches in descending order based on these scores. The top matches (e.g., top 5) are then returned as the most suitable study partners.

Function: **calculateMatchScore**

    Purpose: This function calculates the compatibility score between two student profiles. The score is derived based on various weighted criteria, ensuring a nuanced and comprehensive match.
    Technical Approach: The compatibility score is an aggregate of several factors - subjects of interest, skill levels, study goals, available times, and study mode preferences. Each of these factors is compared using dedicated helper functions, and their outputs are weighted according to predefined criteria importance (configurable and subject to fine-tuning based on empirical data)


**Helper Functions:**
    compareSubjects: Might use a set-based approach to find common subjects and assign a score based on the number of matches.
    compareSkillLevel: Could implement a numeric difference calculation, where smaller differences yield higher scores.
    compareStudyGoals: Utilizes string comparison or keyword matching to assess the alignment of study goals.
    compareAvailability: Likely employs a time-slot comparison algorithm, where overlapping availability slots receive higher scores.
    compareStudyMode: Simple binary comparison, returning a higher score for matching preferences.

