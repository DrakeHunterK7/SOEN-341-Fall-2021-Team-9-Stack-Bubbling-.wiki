<p>[This data structure is subject to change]<\p>
[If data structure changed, please update in here as well]
[but for now, design our database & api that way]

[User]
- Username [Unique String]
- Password [String]

[Question]
- Title           [String]
- Body            [String]
- Username        [String]
- Date_Posted     [DateTime]
- Upvote          [Integer]
- Downvote        [Integer]
- List_of_Answer  [List[Answer]]

[Answer]
- Body         [String]
- Username     [String]
- Date_Posted  [DateTime]
- Upvote       [Integer]
- Downvote     [Integer]
