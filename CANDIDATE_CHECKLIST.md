# Task Manager - Debugging Exercise

## Welcome!

This is a live coding exercise where you'll debug a Next.js Task Manager application. The app has several bugs that prevent it from working correctly. Your goal is to identify and fix as many bugs as you can.

## Time: 45 minutes

## What's Working
- ✅ Project setup and dependencies
- ✅ Basic UI and styling
- ✅ Component structure

## What's NOT Working
There are **multiple bugs** throughout the codebase that need to be fixed. The app should allow you to:
- Add new tasks
- Mark tasks as complete/incomplete
- Filter tasks (All, Active, Completed)
- Delete tasks
- Clear completed tasks
- See live statistics
- Persist tasks in localStorage

## Your Approach

### 1. First, Explore (5-10 minutes)
- [ ] Run the development server
- [ ] Try using the app - what works? What doesn't?
- [ ] Open browser DevTools and check the console
- [ ] Review the component structure
- [ ] Read through the code to understand the architecture

### 2. Identify Bugs (Throughout)
- [ ] Test each feature systematically
- [ ] Look for console errors/warnings
- [ ] Check if state updates are working
- [ ] Verify user interactions behave as expected
- [ ] Think about React best practices

### 3. Fix Bugs (30-35 minutes)
- [ ] Prioritize bugs by severity
- [ ] Fix one bug at a time
- [ ] Test after each fix
- [ ] Think out loud about your approach
- [ ] Don't hesitate to ask questions

### 4. Communicate
- Talk through your thought process
- Explain why you think something is a bug
- Discuss your solution approach
- Mention any trade-offs or alternatives

## Areas to Check

Here are some areas where bugs commonly occur:

### React Hooks
- [ ] Are dependencies correct in useEffect?
- [ ] Are there any infinite loops?
- [ ] Is state being updated correctly?

### Event Handlers
- [ ] Do form submissions work properly?
- [ ] Are events being handled correctly?

### State Management
- [ ] Is state being mutated directly?
- [ ] Are new references being created?
- [ ] Is immutability being maintained?

### List Rendering
- [ ] Are there any console warnings?
- [ ] Are keys being used properly?

### Logic Errors
- [ ] Do filters work as expected?
- [ ] Are conditions correct?
- [ ] Is data being processed properly?

### TypeScript/Types
- [ ] Are there any type errors?
- [ ] Are types being used correctly?

## Tips

1. **Use the browser DevTools** - Console warnings are your friend!
2. **Think incrementally** - Fix one thing at a time
3. **Test frequently** - Verify your fixes work
4. **Ask questions** - This is a collaborative exercise
5. **Time management** - Don't get stuck on one bug for too long

## Getting Started

```bash
# Install dependencies (if not already done)
npm install

# Run the development server
npm run dev

# Open http://localhost:3000
```

## What Success Looks Like

When all bugs are fixed:
- ✅ You can add tasks without page reload
- ✅ Tasks toggle between complete/incomplete when clicked
- ✅ All three filters (All/Active/Completed) work correctly
- ✅ Statistics update in real-time
- ✅ Tasks persist after page refresh
- ✅ No console errors or warnings
- ✅ Deleting tasks works smoothly

## Remember
- There's no single "right" way to approach this
- We're interested in your problem-solving process
- It's okay if you don't fix everything
- Communication is just as important as the code

Good luck!
