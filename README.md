# RESTTEST
RESTTEST
# 1. Create and switch to a new branch from main
git switch -c fix/login-timeout-error

# 2. Stage and commit your changes
git add src/auth/session.js tests/auth/session.test.js
git commit -m "fix(auth): extend session refresh timeout to 30s"

# 3. Push the branch to GitHub
git push -u origin fix/login-timeout-error
