<%*
// 1. Parse YYYY-MM-DD from the filename; fall back to today if untitled
const date = moment(tp.file.title, "YYYY-MM-DD", true).isValid()
  ? moment(tp.file.title, "YYYY-MM-DD")
  : moment();

const dayName = date.format("dddd");
const weekStr = date.format("YYYY-[W]WW");
const weeklyPath = `Periodic Notes/Weekly/${weekStr}.md`;

// 2. Fallback schedule if the weekly note doesn't exist yet or the row is left blank
const defaultSchedule = {
  Monday: "Full Body Strength",
  Tuesday: "Active Rest",
  Wednesday: "Volleyball (Cardio)",
  Thursday: "Full Body Strength",
  Friday: "Flexibility",
  Saturday: "Active Rest",
  Sunday: "Volleyball (Cardio)"
};

let todayWorkout = defaultSchedule[dayName];

// 3. Read directly from Periodic Notes/Weekly/YYYY-[W]WW.md
const weeklyFile = app.vault.getAbstractFileByPath(weeklyPath);

if (weeklyFile) {
  const content = await app.vault.read(weeklyFile);
  // Matches the Markdown table row: | Monday | 12/01 | Exercise Name | [ ] |
  const rowRegex = new RegExp(`^\\|\\s*${dayName}\\s*\\|[^|]*\\|\\s*([^|]+?)\\s*\\|`, "im");
  const match = content.match(rowRegex);

  if (match && match[1].trim() !== "") {
    todayWorkout = match[1].trim();
  }
}
-%>
---
type: daily-note
date: <% date.format("YYYY-MM-DD") %>
week: "[[<% weekStr %>]]"
quarter: "<% date.format("YYYY-[Q]Q") %>"
year: "<% date.format("YYYY") %>"
workout_type: "<% todayWorkout %>"
workout_done: false
tags:
  - daily-note
---

# <% date.format("dddd, MMMM D, YYYY") %>

<< [[<% date.clone().subtract(1, 'days').format("YYYY-MM-DD") %>|Yesterday]] | [[<% weekStr %>|Week <% date.format("WW") %>]] | [[<% date.clone().add(1, 'days').format("YYYY-MM-DD") %>|Tomorrow]] >>

> [!info] Today's Focus
> - **Planned Workout:** <% todayWorkout %>
> - **Top Priority:** 

---

## Interesting Things of the Day

1. 

## Accomplishments and Things to be Grateful For

1. 
