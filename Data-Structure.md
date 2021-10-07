<p>This data structure is subject to change</p>
<p>If data structure changed, please update in here as well</p>
<p>but for now, design our database & api that way</p>
<p>.</p>
<p>.</p>
<p>[User]</p>
<p>- UserID    [Unique String]</p>
<p>- Password  [String]</p>
<p>- Email     [String]</p>
<p>- CreatedAt [DateTime]</p>
<p>- Upvote    [List<<QuestionID/AnswerID>>]</p>
<p>- Downvote  [List<QuestionID/AnswerID>]</p>
<p>- Questions [List<QuestionID>]</p>
<p>- Answers   [List<AnswerID>]</p>
<p>.</p>
<p>[Question]</p>
<p>- QuestionID      [Unique String]</p>
<p>- Title           [String]</p>
<p>- Body            [String]</p>
<p>- UserID          [String]</p>
<p>- Date_Posted     [DateTime]</p>
<p>- Upvote          [List<UserID>]</p>
<p>- Downvote        [List<UserID>]</p>
<p>- List_of_Answer  [List[Answer]]</p>
<p>.</p>
<p>[Answer]</p>
<p>- AnswerID     [Unique String]</p>
<p>- Body         [String]</p>
<p>- UserID       [String]</p>
<p>- Date_Posted  [DateTime]</p>
<p>- Upvote       [List<UserID>]</p>
<p>- Downvote     [List<UserID>]</p>
<p>- IsBestAnswer [Boolean]</p>
