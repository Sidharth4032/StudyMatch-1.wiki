

Function: **findStudyMatches**

    Functionality: This function is the entry point for finding suitable study partners. It first retrieves the profile data of the requesting student, including their subject interests, skill levels, and availability for study sessions.
    Algorithm Flow: The function then fetches profiles of all other registered students from the database. It iterates over these profiles and employs the calculateMatchScore function for each potential match. After computing match scores, it sorts the potential matches in descending order based on these scores. The top matches (e.g., top 5) are then returned as the most suitable study partners.

Function: **calculateMatchScore**

    Purpose: This function calculates the compatibility score between two student profiles. The score is derived based on various weighted criteria, ensuring a nuanced and comprehensive match.
    Technical Approach: The compatibility score is an aggregate of several factors - subjects of interest, skill levels, study goals, available times, and study mode preferences. Each of these factors is compared using dedicated helper functions, and their outputs are weighted according to predefined criteria importance (configurable and subject to fine-tuning based on empirical data)


### Helper Functions

**compareSubjects**
- **Approach**: This one's like finding common ground. It takes a look at the subjects each student is into and uses a set-based approach to find matches. The more subjects they have in common, the higher the score. It's all about finding those shared interests.

**compareSkillLevel**
- **Mechanism**: Here, we play a numbers game. It's about how close or far apart students are in their skill levels. The closer they are, the better the match. It calculates the numeric difference between skill levels, so smaller gaps mean higher scores.

**compareStudyGoals**
- **Strategy**: This function digs into what students want to get out of their study sessions. It uses string comparison or keyword matching to see how well their study goals align. If they're shooting for the same stars, they score higher.

**compareAvailability**
- **Method**: It's all about timing with this one. It checks when students are free to hit the books and compares their available time slots. The more their schedules overlap, the higher the score. It's like syncing calendars for the perfect study date.

**compareStudyMode**
- **Technique**: This one's straightforward. It looks at how each student likes to study (like solo or group study) and does a binary comparison. If they match, bingo, the score goes up. It's about pairing up students who study in the same way.

