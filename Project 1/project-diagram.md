# Project 1 Diagram

```mermaid
flowchart TD
    Visitor --> Home["index.html - Food delivery landing page"]

    Home --> Header["Header and navigation"]
    Home --> Hero["Hero section: logo, message, search field"]
    Home --> Benefits["Food delivery benefits"]
    Home --> Footer["Copyright footer"]

    Header --> Investor["investor.html - Investor Relations"]
    Header --> Placeholders["Add restaurant, Login, Signup links"]

    Home --> CSS["css/style.css - Page styles and layout"]
    Home --> JS["js/script.js - Search field focus/blur animation"]
    Hero --> Logo["img/logo.png"]
    Hero --> Background["img/bg.png"]
```

The search field currently changes width on focus and blur; it does not search for restaurants. The Add restaurant, Login, and Signup links are placeholders.
