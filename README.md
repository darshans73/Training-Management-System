**Training Management System – Phase 0**
**Project Overview**
This project implements the core data structures and algorithms required for a Training Management System (TMS). It focuses on searching learner records, sorting rosters, detecting duplicate enrollments, and maintaining a unique learner roster using Core Java.

All operations are performed in memory without a database, external libraries, or built-in sorting and searching algorithms.

**Technologies and Java Concepts**
- Core Java (Java 16 or later)
- Java Collections Framework
- List and ArrayList
- HashSet and LinkedHashSet
- Java Records
- Loops and conditional statements
- Manual searching and sorting algorithms
  
**Features and Algorithms**
**1. Fast Learner Search by ID**
- Method: findLearnerById()
- Algorithm: Binary Search
- Searches an ID-sorted list by reducing the search range by half in each iteration.
- Returns the learner object if found, otherwise returns null.
- Time complexity: O(log n)
- Extra space complexity: O(1)
**2. Leaderboard Roster Sorting**
- Method: sortLeaderboard()
- Algorithm: Bubble Sort (descending order)
- Sorts learners from highest marks to lowest marks.
- Preserves the original arrival order of learners with equal marks using stable sorting.
- Time complexity: O(n²)
- Extra space complexity: O(n)
**3. Alphabetical Attendance Roster**
- Method: sortByName()
- Algorithm: Bubble Sort (ascending order)
- Uses compareTo() to compare learner names alphabetically.
- Sorts a copy of the list without modifying the original records.
- Time complexity: O(n²), assuming bounded name lengths
- Extra space complexity: O(n)
**4. Duplicate Enrollment Detection**
- Method: findDuplicateIds()
- Technique: Hashing
- Uses HashSet to track visited IDs and LinkedHashSet to store duplicate IDs only once in detection order.
- Detects duplicates in a single pass without nested loops.
- Time complexity: O(n) expected
- Extra space complexity: O(n)
**5. Clean Unique Roster**
- Method: removeDuplicates()
- Technique: Hashing and order preservation
- Uses HashSet to check uniqueness and ArrayList to store the first registration of each learner.
- Preserves the original registration order.
- Time complexity: O(n) expected
- Extra space complexity: O(n)
  
**Complexity Analysis**
## Time and Space Complexity

| Operation | Algorithm / Technique | Time Complexity (Worst Case Unless Noted) | Extra Space Complexity |
|-----------|-----------------------|--------------------------------------------|------------------------|
| Learner Search | Binary Search | O(log n) | O(1) |
| Leaderboard Sorting | Bubble Sort | O(n²) | O(n) |
| Alphabetical Sorting | Bubble Sort | O(n²) | O(n) |
| Duplicate Detection | Hashing | O(n) expected | O(n) |
| Remove Duplicates | Hashing | O(n) expected | O(n) |

Here, n is the number of learner records. Binary Search assumes an already sorted list with constant-time indexed access, such as ArrayList. The initial ID sorting in main() takes O(n²) time and O(n) extra space including the copied list. Bubble Sort itself uses O(1) auxiliary space, but both roster sorting methods use O(n) extra space to protect the original list. Hashing complexities assume normal hash-table performance.

**Sample Results**
**Test Case	Result**
Search ID 105	Sara
Search ID 101	Ravi
Search ID 999	null
Highest Marks	Ravi (91), Sara (91)
Duplicate IDs	[104, 107]
Unique Learner IDs	[104, 101, 107, 102, 105, 103]
Original Record Count	8
Unique Learner Count	6

**How to Run**
Make sure Java 16 or later is installed. Open a terminal in the directory containing CapstonePhase0.java.

**Compile the program:**
javac CapstonePhase0.java
**Run the program:**
java CapstonePhase0

**Learning Outcomes**
- Implementing Binary Search and Bubble Sort manually.
- Understanding stable sorting and time-space trade-offs.
- Using hashing for efficient duplicate detection.
- Preserving original data and registration order.
- Applying data structures and algorithms to a real-world training management scenario.
