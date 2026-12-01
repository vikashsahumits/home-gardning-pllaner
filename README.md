# home-gardning-pllaner
GREENPLOT - HOME GARDENING PLANNER (student project)

FILES
index.html    - Home page (tip button, checklist)
plants.html   - Plants table (data comes from plants.xml)
planner.html  - Task planner form + list
calendar.html - Planting calendar + water calculator
contact.html  - Contact form with validation
style.css     - All design (colours, flexbox, table style)
script.js     - All JavaScript features
plants.xml    - Plant data in XML

HOW TO RUN
1. Keep all files in the same folder.
2. Open index.html in the browser.
3. For the Plants page, run "python -m http.server" in the folder and open
   localhost:8000 (the browser blocks XML files when opened directly).

JAVASCRIPT FEATURES
1. Dark mode button
2. Random gardening tip
3. Search / filter / sort plants from XML
4. Task planner (add, done, delete, saved in browser)
5. Month highlight in calendar + water calculator
Form validation: planner form, water form, contact form.

WELL-FORMED XML RULES USED IN plants.xml
- Starts with <?xml version="1.0" encoding="UTF-8"?>
- Only one root tag (<garden>)
- Every opening tag has a closing tag
- Tags are nested properly
- Attribute values are in quotes (id="1")
