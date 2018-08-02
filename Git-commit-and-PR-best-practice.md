### One commit, one change
> An atomic commit should be able to be reverted or applied without side effects.

> If a commit does more than one thing, it might be impossible to understand in the future why those lines in the system were changed

### Commit small and often

When we just started one task, we completely have no idea how big this commit become. Here is steps I tried to make it small:

1. Before making any code change, try to understand from high level such as which component or class could be affected.
2. Divide big and complex task into small and focusing-one-thing tasks.
3. Build task dependency diagram.
4. Finish task without any dependency first. Then commit this small task.
5. If when doing some tasks, we spot other new tasks should be done first. Then do that task first. Using staging to commit that task first.
6. Every time commit, think twice whether commit could be split.  

### Commit complete and well tested code

We might need to commit untested changes in our local repository or private branch for the purpose of keeping code backup or test could be done in local enviroment. But before publishing your commit, make sure it is tested.

### Write a great commit message

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

### One pull request, one concern

> A Pull Request represents a way to deliver value to the application in the form of a set of changes that together form a high-level concern

### Reference 

- The Art of the Commit - http://alistapart.com/article/the-art-of-the-commit
- How to Write a Git Commit Message - https://chris.beams.io/posts/git-commit/
- One commit, one change https://medium.com/@fagnerbrack/one-commit-one-change-3d10b10cebbf
