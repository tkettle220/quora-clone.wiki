# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`

## NavBar
+ `NavBar`
  + Components:
    + `AskQuestionContainer` + `AskQuestionButton`
      + State: `users`
    + `QuestionSearchContainer` + `QuestionSearchInputField`
      + State: `users`

**Note:** All other components are rendered inside of `MainPage`

## Feed

+ `TopicIndexContainer` + `TopicIndex`
  + Route: `/#/feed`
  + State: `topics`, `users`
  + Components:
    + `TopicIndexItemContainer` + `TopicIndexItem`
      + State: `topics[:id]`,`questions`, `users`, `ui`
      + Components:
          + `QuestionItem`
            + State: `questions[:id]`, `users`, `ui`
            + Components:
              + `Upvote`
                + State: `users`
              + `Downvote`
                + State: `users`
              + `ShareListContainer` + `ShareList`
                + State: `questions[:id], users[:id]`
                + Components:
                  + `ShareListItem`
                    + State: `questions[:id], users[:id]`

+ `FeedSidebarContainer` + `FeedSidebarIndex`
  + Route: `/#/feed`
  + State: `topics`, `users[:id]`
  + Components:
    + `FeedSidebarItemContainer` + `FeedSidebarItem`
      + State: `topics[:id]`, `ui`


##QuestionDetailView
+ `QuestionShowContainer` + `QuestionShow`
  + Route: `/#/questions/:questionId`
  + State: `questions[:id]`, `users[:id]`, `ui`
  + Components:
    + `AnswerIndexContainer` + `AnswerIndex`
      + State: `answers`, `users`, `ui`
      + Components:
          + `AnswerItem`
            + State: `answers[:id]`, `users`, `ui`
            + Components:
              + `Upvote`
                + State: `users`
              + `Downvote`
                + State: `users`
              + `ShareListContainer` + `ShareList`
                + State: `questions[:id], users[:id]`
                + Components:
                  + `ShareListItem`
                    + State: `questions[:id], users[:id]`
    + `TagIndexContainer` + `TagIndex`
      + State: `tags[:id]`,`tags`, `users`, `ui`
      + Components:
          + `TagItem`
            + State: `tags[:id]`, `users`, `ui`
          + `AddTagButton`
            + State: `users`, `questions[:id]`
    + `RelatedQuestionsContainer` + `RelatedQuestions`
      + `RelatedQuestionItem`
        + State: `questions[:id]`, `ui`
    + `QuestionStatsContainer` + `QuestionStats`
    + `AddCommentFormContainer` + `AddCommentForm`
      + State: `questions[:id]`, `users`, `ui`
      + Components:
          + `AddCommentButton`
            + State: `questions[:id]`, `users`
          + `AddCommentInputField`
            + State: `answers[:id]`, `users`


+ `QuestionFormContainer` + `QuestionForm`
  + Route: `/#/questions/new`
  + State:`errors.chirpForm`

## QuestionsSearch
+ `QuestionSearchIndexContainer` + `QuestionSearchIndex`
  + Route: `/#/feed/search`
  + State: `ui`
  + Components:
    + `QuestionSearchIndexItem`
      + State: none (will be made with separate ajax)
    + `AskNewQuestionButton`

## AskQuestionForm
+ `AskQuestionFormContainer` + `AskQuestionForm`
  + Route: `/#/feed/ask_question`
  + State: `users[:id]`, `ui`
  + Components:
    + `AskQuestionButton`
