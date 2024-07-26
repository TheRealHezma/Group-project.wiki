
# TaskWave Frontend Routes

```
URL:   ‘/’
View: Homepage (splash page w/login and signup options)

URL: ‘/’ modal signup or modal login
Redirect: ‘/domain/users/:userId’

URL: ‘/domain/users/:userId’
View: User’s profile page (either a list of user’s boards created or member of / if no boards created: Button with “Create your first board”

URL: ‘/domain/boards/:boardId’
View: board view including lists, cards and content

URL: ‘/domain/cards/:cardId’
View; Card details including card_tasks, assignees, comments (open modal)

URL: ‘/domain/comments/:commentId’
View: Create a new comment or reply in comment thread, cancel/save

URL: ‘/domain/boards/new’
View: Create a new board, cancel/save

URL: ‘/domain/lists/new’
View: Create a new list, cancel/save

URL: ‘/domain/cards/new’
View: Create a new card, cancel/save

URL: ‘/domain/tasks/new’
View: Create a new task, cancel/save

URL: ‘/domain/comments/new’
View: Create a new comment, cancel/save

URL: ‘/domain/boards/:boardId/edit’
View: Edit a board, cancel/save

URL: ‘/domain/lists/:listId/edit’
View: Edit a list, cancel/save

URL: ‘/domain/cards/:cardId/edit’
View: Edit a card, cancel/save

URL: '/domain/tasks/:taskId/edit'
View: Edit a task, cancel/save

URL: ‘/domain/comments/:commentId/edit
View: Edit a comment, cancel/save

```