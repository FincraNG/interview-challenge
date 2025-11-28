# Task Manager - Frontend Debugging Interview

A Next.js Task Manager application with intentional bugs for technical interview purposes.

## Purpose

This project is designed for live coding interviews to assess a candidate's:
- Debugging and problem-solving skills
- React and Next.js knowledge
- Understanding of common frontend patterns
- Code quality and best practices
- Communication and thought process

## Setup

### Prerequisites
- Node.js 18+ and npm
- A code editor (VS Code recommended)
- A modern web browser

### Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Open http://localhost:3000
```

## Project Structure

```
interview-challenge/
├── app/
│   ├── page.tsx              # Main page with task management logic
│   ├── layout.tsx            # Root layout
│   └── globals.css           # Global styles
├── components/
│   ├── TaskForm.tsx          # Form for adding new tasks
│   └── TaskList.tsx          # List display and filtering
├── types/
│   └── task.ts               # TypeScript type definitions
├── INTERVIEWER_GUIDE.md      # Complete bug list and solutions
├── CANDIDATE_CHECKLIST.md    # Candidate instructions
└── README.md                 # This file
```

## For Interviewers

### Before the Interview
1. Clone/download this repository
2. Run `npm install`
3. Verify the app runs (`npm run dev`)
4. Review `INTERVIEWER_GUIDE.md` for all bug details
5. Decide which hints you might provide

### During the Interview
1. Share your screen or give candidate access to the codebase
2. Give candidate the `CANDIDATE_CHECKLIST.md` file
3. Allow 5-10 minutes for exploration
4. Observe their debugging approach
5. Provide hints if they get stuck (see INTERVIEWER_GUIDE.md)
6. Discuss solutions and trade-offs

### Bug Summary
There are **6 bugs** of varying difficulty:
1. Form submission not preventing default (Easy)
2. Filter logic error (Medium)
3. Missing key prop in list (Easy)
4. Missing useEffect dependencies (Medium)
5. Date deserialization from localStorage (Medium-Hard)
6. Direct state mutation (Hard)

See `INTERVIEWER_GUIDE.md` for complete details.

## For Candidates

Read `CANDIDATE_CHECKLIST.md` for instructions on how to approach this exercise.

## Technologies Used

- **Next.js 15** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **localStorage** - Data persistence

## Features (When Fixed)

- ✅ Add tasks with title and priority
- ✅ Mark tasks as complete/incomplete
- ✅ Filter by All/Active/Completed
- ✅ Delete individual tasks
- ✅ Clear all completed tasks
- ✅ Live statistics dashboard
- ✅ Data persistence with localStorage

## Interview Tips

### For Candidates
- Think out loud - explain your reasoning
- Use browser DevTools extensively
- Test frequently after each change
- Don't be afraid to ask questions
- Focus on systematic debugging

### For Interviewers
- Look for problem-solving process, not just speed
- Assess communication skills
- Evaluate understanding of React fundamentals
- Consider time management and prioritization
- Focus on the journey, not just the destination

## Evaluation Criteria

### Technical Skills
- Problem identification
- Debugging methodology
- React/Next.js knowledge
- Code quality
- Best practices

### Soft Skills
- Communication
- Systematic thinking
- Time management
- Collaboration
- Handling ambiguity

## Customization

Want to adjust difficulty?

**Make it easier:**
- Give candidates the list of bugs upfront
- Reduce number of bugs to 3-4
- Allow more time

**Make it harder:**
- Add TypeScript strict mode issues
- Add performance optimization challenges
- Include API integration bugs
- Add more subtle React anti-patterns

## License

This project is for interview purposes. Feel free to modify and adapt for your needs.
