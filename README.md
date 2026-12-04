# AASU SWE Major Planner

An interactive degree planner for **Software Engineering** students at **Abdullah Al Salem University (AASU)**, built from the official 2023–2024 major sheet (132 credit hours).

**Live site:** https://mohdazem.github.io/aasu-swe-planner/

Mark the courses you've passed, and the planner works out what you can take next, what each course unlocks, and how close you are to graduating.

---

## Features

- **Courses**: every course in the major sheet, color-coded by status:
  - 🟢 Completed
  - 🔵 Available now
  - 🟡 Available with a co-requisite
  - 🔴 Locked (prerequisites missing)
  - ⚪ Elective you haven't planned yet
- **Graph**: a zoomable prerequisite map. Click any course to highlight its full chain of prerequisites and the courses it unlocks.
- **Planner**: drag and drop courses into semesters. It flags conflicts, such as a course scheduled before its prerequisite or a lab separated from its lecture, and can **build a suggested plan** for you based on a credit limit you set.
- **Progress**: graduation percentage, credits left, progress per requirement group, the capstone 96-credit gate, and the "highest leverage" courses to take next.
- **GPA calculator**: pick a grade for each passed course to get your CGPA, set expected grades for next semester to see where you'll land, and enter a target GPA to see the semester GPA you need.
- **Search and filters** by code, name, status or level.
- **Export / import** your progress as JSON, or **save your plan as a PDF**.
- **Undo / redo** and keyboard shortcuts (press `?` in the app).

## How to use

1. Open the [live site](https://mohdazem.github.io/aasu-swe-planner/).
2. In the **Courses** tab, click **Mark passed** on every course you've completed.
3. Check the **Progress** tab to see where you stand.
4. Go to **Planner** and click **Build a suggested plan**, then drag courses around until it fits you.

Your progress is saved in your own browser. Nothing is uploaded anywhere. To move it to another device, use **Menu → Export progress**, then **Import progress** on the other device.

## Run it locally

It's a single HTML file with no build step and no dependencies.

```bash
git clone https://github.com/MohdAzem/aasu-swe-planner.git
```

Then open `index.html` in any browser.

## Other majors

All the course data lives in one `CURRICULUM` object at the top of the script. To adapt the planner to another AASU major:

- edit that object, **or**
- export the curriculum from the menu, edit the JSON, and load it back with **Menu → Load another major sheet**.

## Contributing

Spotted a wrong prerequisite, a missing course, or a bug? [Open an issue](https://github.com/MohdAzem/aasu-swe-planner/issues) or send a pull request.

## Disclaimer

This is an **unofficial** student project and isn't affiliated with or endorsed by Abdullah Al Salem University. Always confirm your plan with your academic advisor and the official major sheet.

## License

[MIT](LICENSE). Made by **Mohammad Azem**, AASU Software Engineering student.
