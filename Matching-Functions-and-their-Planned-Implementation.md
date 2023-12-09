

Function: **findStudyMatches**

    Functionality: This function is the entry point for finding suitable study partners. It first retrieves the profile data of the requesting student, including their subject interests, skill levels, and availability for study sessions.
    Algorithm Flow: The function then fetches profiles of all other registered students from the database. It iterates over these profiles and employs the calculateMatchScore function for each potential match. After computing match scores, it sorts the potential matches in descending order based on these scores. The top matches (e.g., top 5) are then returned as the most suitable study partners.

Function: **calculateMatchScore**

    Purpose: This function calculates the compatibility score between two student profiles. The score is derived based on various weighted criteria, ensuring a nuanced and comprehensive match.
    Technical Approach: The compatibility score is an aggregate of several factors - subjects of interest, skill levels, study goals, available times, and study mode preferences. Each of these factors is compared using dedicated helper functions, and their outputs are weighted according to predefined criteria importance (configurable and subject to fine-tuning based on empirical data)

