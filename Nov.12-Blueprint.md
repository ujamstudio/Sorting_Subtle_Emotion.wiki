## System Structure (Text Version)

### 1. Input Generation

[Input 1: Voice]
Local Program
      |
      v
    Voice
      |
      +-- (Whisper, OpenAI) --> [Output: Content]
      |
      +-- (Custom Program) --> [Output: Emotion (Voice)]


[Input 2: Face]
Face
      |
      v
iPhone True Depth
      |
      +---------------------> [Output: Emotion (Face)]
      |
      +--> iPhone Based Program (Parallel Process)
|
+------> iPhone Based Program (Parallel Process)


[Input 3: Chat]
Existing Chat
      |
      v
    [Output: Existing Chat]


----------------------------------------------------
### 2. Central Processing and Aggregation

[Output: Content] ---------------+
                             |
[Output: Existing Chat] -----> Combine
                             |
                             v
                           Process
                             |
[Output: Emotion (Voice)] ---+
                             |
[Output: Emotion (Face)] ----+
                             |
                             v
                       Educating Model