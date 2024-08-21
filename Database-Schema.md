

![Untitled (2)](https://github.com/user-attachments/assets/18c86325-1361-4924-81db-ff51412311f1)


## Users 

### GET /api/users/

### Returns the information for all users

### GET /api/users/:id

### Returns the information for one user

## Contests

### GET /api/contests/

### Returns all contests

### POST /api/contests/

### Creates a new contest

### PUT /api/contests/:id

### Edits an existing contest if user is the host.

### DELETE /api/contests/:id

### Deletes an existing contest if user is the host.

## Submissions

### GET /api/contests/:id/submissions

### Returns all submissions for a specified contest

### POST /api/contests/:id/submissions

### Creates a new contest submission for a specific contest

### PUT /api/contests/:contest_id/submissions/:submissions_id

### Edits a submission for a specific contest if the user owns the submission.

### DELETE /api/contests/:id

### Deletes a contest if no submissions have been made.
