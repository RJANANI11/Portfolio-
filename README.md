# Ex01 Portfolio
## Date: 02.12.26

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
**index.html**
```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Janani | Portfolio</title>

    <link rel="stylesheet" href="style.css">
</head>

<body bgcolor="#050A07" text="#FFFFFF" link="#3DDC6B" vlink="#3DDC6B" alink="#9CF0B5">

<font face="Arial, Helvetica, sans-serif">

<!-- ============ NAVBAR ============ -->

<table width="92%" align="center" cellpadding="14" cellspacing="0">
    <tr valign="middle">
        <td width="25%">
            <svg width="36" height="36" viewBox="0 0 36 36" xmlns="http://www.w3.org/2000/svg">
                <polygon points="18,2 33,10 33,26 18,34 3,26 3,10" fill="#2FBF5E"/>
                <polyline points="11,14 17,18 11,22" fill="none" stroke="#FFFFFF" stroke-width="2.5"/>
                <line x1="19" y1="23" x2="26" y2="23" stroke="#FFFFFF" stroke-width="2.5"/>
            </svg>
            <font size="5"><b>&nbsp;Janani</b></font>
        </td>

        <td width="50%" align="center">
            <font size="2">
                <a href="#home"><b>HOME</b></a> &nbsp;&nbsp;&nbsp;
                <a href="#numbers">HIGHLIGHTS</a> &nbsp;&nbsp;&nbsp;
                <a href="#skills">SKILLS</a> &nbsp;&nbsp;&nbsp;
                <a href="#education">EDUCATION</a> &nbsp;&nbsp;&nbsp;
                <a href="#contact">CONTACT</a>
            </font>
        </td>

        <td width="25%" align="right">
            <table bgcolor="#2FBF5E" cellpadding="9" cellspacing="0">
                <tr>
                    <td>
                        <font size="2" color="#FFFFFF">
                            <a href="#contact">
                                <font color="#FFFFFF"><b>Get in Touch</b></font>
                            </a>
                        </font>
                    </td>
                </tr>
            </table>
        </td>
    </tr>
</table>

<!-- ============ HERO ============ -->

<a name="home" id="home"></a>

<table width="92%" align="center" cellpadding="20" cellspacing="0">
    <tr valign="middle">
        <td width="55%">
            <font size="7">
                <b>
                    I Build Software<br>
                    With Curiosity<br>
                    and <font color="#3DDC6B">Passion</font>
                </b>
            </font>

            <br><br>

            <font size="3" color="#C8D6CC">
                Hi, I'm Janani, a 3rd year B.E. Computer Science and Engineering
                student at Saveetha Engineering College, learning to turn ideas into
                clean, working code.
            </font>

            <br><br><br>

            <table cellpadding="0" cellspacing="0">
                <tr valign="middle">
                    <td>
                        <table bgcolor="#2FBF5E" cellpadding="12" cellspacing="0">
                            <tr>
                                <td>
                                    <a href="#skills">
                                        <font color="#FFFFFF"><b>See my skills &rarr;</b></font>
                                    </a>
                                </td>
                            </tr>
                        </table>
                    </td>

                    <td>&nbsp;&nbsp;&nbsp;</td>

                    <td>
                        <a href="#education">
                            <font color="#FFFFFF" size="2">Learn more about me &rarr;</font>
                        </a>
                    </td>
                </tr>
            </table>
        </td>

        <td width="45%" align="center">
            <table cellpadding="8" cellspacing="0">
                <tr valign="top">

                    <!-- Left column -->
                    <td>
                        <table bgcolor="#0D1A12" border="1" bordercolor="#1F3A28"
                            cellpadding="14" cellspacing="0" width="190">
                            <tr>
                                <td align="center">
                                    <font size="6"><b>4+</b></font><br>
                                    <font size="2" color="#C8D6CC">
                                        Programming<br>Languages
                                    </font><br>

                                    <svg width="150" height="130" viewBox="0 0 150 130"
                                        xmlns="http://www.w3.org/2000/svg">
                                        <defs>
                                            <linearGradient id="g1" x1="0" y1="0" x2="1" y2="1">
                                                <stop offset="0" stop-color="#9CF0B5"/>
                                                <stop offset="1" stop-color="#14703A"/>
                                            </linearGradient>
                                        </defs>

                                        <polygon points="75,8 130,38 130,92 75,122 20,92 20,38"
                                            fill="none" stroke="url(#g1)" stroke-width="10"
                                            stroke-linejoin="round"/>

                                        <polygon points="75,32 108,50 108,80 75,98 42,80 42,50"
                                            fill="none" stroke="#2FBF5E" stroke-width="5"
                                            stroke-linejoin="round"/>

                                        <line x1="75" y1="8" x2="75" y2="32"
                                            stroke="#2FBF5E" stroke-width="4"/>

                                        <line x1="130" y1="38" x2="108" y2="50"
                                            stroke="#2FBF5E" stroke-width="4"/>

                                        <line x1="20" y1="38" x2="42" y2="50"
                                            stroke="#2FBF5E" stroke-width="4"/>
                                    </svg>
                                </td>
                            </tr>
                        </table>

                        <br>

                        <table bgcolor="#0D1A12" border="1" bordercolor="#1F3A28"
                            cellpadding="12" cellspacing="0" width="190">
                            <tr>
                                <td align="center">
                                    <font size="2"><b>100% Eager to Learn</b></font>
                                </td>
                            </tr>
                        </table>
                    </td>

                    <!-- Right column -->
                    <td>
                        <table bgcolor="#0D1A12" border="1" bordercolor="#1F3A28"
                            cellpadding="0" cellspacing="0" width="190">
                            <tr>
                                <td align="center">

                                    <!-- Avatar illustration -->
                                    <svg width="190" height="230" viewBox="0 0 190 230"
                                        xmlns="http://www.w3.org/2000/svg">

                                        <defs>
                                            <linearGradient id="bg2" x1="0" y1="0" x2="0" y2="1">
                                                <stop offset="0" stop-color="#14402A"/>
                                                <stop offset="1" stop-color="#07130C"/>
                                            </linearGradient>
                                        </defs>

                                        <rect width="190" height="230" fill="url(#bg2)"/>

                                        <!-- shoulders / jacket -->
                                        <path d="M10,230 C15,175 55,160 95,160 C135,160 175,175 180,230 Z"
                                            fill="#2E8B57"/>

                                        <path d="M75,160 L95,200 L115,160 Z" fill="#F4F1EA"/>

                                        <!-- neck -->
                                        <rect x="82" y="135" width="26" height="30" fill="#D9A27E"/>

                                        <!-- hair back -->
                                        <path d="M48,95 C40,40 150,40 142,95 C148,140 138,165 128,170 L62,170 C52,165 42,140 48,95 Z"
                                            fill="#1C1410"/>

                                        <!-- face -->
                                        <ellipse cx="95" cy="98" rx="38" ry="46" fill="#E8B796"/>

                                        <!-- hair fringe -->
                                        <path d="M57,88 C60,52 130,50 133,88 C120,70 80,66 57,88 Z"
                                            fill="#1C1410"/>

                                        <!-- eyes -->
                                        <circle cx="80" cy="100" r="4" fill="#2B1B12"/>
                                        <circle cx="110" cy="100" r="4" fill="#2B1B12"/>

                                        <!-- smile -->
                                        <path d="M80,122 Q95,136 110,122" fill="none"
                                            stroke="#9A4B3E" stroke-width="3" stroke-linecap="round"/>

                                        <!-- laptop edge -->
                                        <rect x="55" y="198" width="80" height="32" rx="4"
                                            fill="#1E2A23" stroke="#3DDC6B" stroke-width="2"/>
                                    </svg>
                                </td>
                            </tr>
                        </table>

                        <br>

                        <table bgcolor="#0D1A12" border="1" bordercolor="#1F3A28"
                            cellpadding="14" cellspacing="0" width="190">
                            <tr>
                                <td align="center">
                                    <font size="6"><b>3rd</b></font><br>
                                    <font size="2" color="#C8D6CC">Year of B.E. CSE</font>
                                </td>
                            </tr>
                        </table>
                    </td>
                </tr>
            </table>
        </td>
    </tr>
</table>

<!-- ============ TECH STRIP ============ -->

<table width="100%" bgcolor="#0A130E" cellpadding="22" cellspacing="0">
    <tr>
        <td align="center">
            <font size="4" color="#7F9A88">
                <b>C</b> &nbsp;&nbsp;&bull;&nbsp;&nbsp;
                <b>C++</b> &nbsp;&nbsp;&bull;&nbsp;&nbsp;
                <b>Java</b> &nbsp;&nbsp;&bull;&nbsp;&nbsp;
                <b>Python</b> &nbsp;&nbsp;&bull;&nbsp;&nbsp;
                <b>HTML</b> &nbsp;&nbsp;&bull;&nbsp;&nbsp;
                <b>SQL</b> &nbsp;&nbsp;&bull;&nbsp;&nbsp;
                <b>Git</b>
            </font>
        </td>
    </tr>
</table>

<!-- ============ NUMBERS ============ -->

<a name="numbers" id="numbers"></a>

<table width="92%" align="center" cellpadding="30" cellspacing="0">
    <tr valign="middle">
        <td width="28%">
            <font size="5"><b>Turning Ideas<br>Into Code</b></font>
        </td>

        <td width="24%" align="center">
            <font size="7" color="#3DDC6B"><b>4+</b></font><br>
            <font size="2">Programming languages</font>
        </td>

        <td width="24%" align="center">
            <font size="7" color="#3DDC6B"><b>6+</b></font><br>
            <font size="2">Core CS subjects</font>
        </td>

        <td width="24%" align="center">
            <font size="7" color="#3DDC6B"><b>3rd</b></font><br>
            <font size="2">Year of engineering</font>
        </td>
    </tr>
</table>

<hr width="92%" color="#16261C">

<!-- ============ SKILLS ============ -->

<a name="skills" id="skills"></a>

<table width="92%" align="center" cellpadding="20" cellspacing="0">
    <tr valign="top">
        <td width="62%">
            <font size="6"><b>Discover My Core<br>Skills</b></font>
            <br><br>

            <font size="2" color="#9FB3A5">
                A snapshot of the tools, languages and fundamentals I work with while
                building my path as a software engineer.
            </font>

            <br><br>

            <table width="100%" cellpadding="6" cellspacing="6">
                <tr valign="top">

                    <!-- Card 1 -->
                    <td width="33%" bgcolor="#0D1A12">
                        <table cellpadding="10" width="100%">
                            <tr>
                                <td>
                                    <svg width="48" height="48" viewBox="0 0 48 48"
                                        xmlns="http://www.w3.org/2000/svg">
                                        <circle cx="24" cy="24" r="24" fill="#2FBF5E"/>
                                        <polyline points="17,18 11,24 17,30" fill="none"
                                            stroke="#FFFFFF" stroke-width="3"
                                            stroke-linecap="round" stroke-linejoin="round"/>
                                        <polyline points="31,18 37,24 31,30" fill="none"
                                            stroke="#FFFFFF" stroke-width="3"
                                            stroke-linecap="round" stroke-linejoin="round"/>
                                        <line x1="27" y1="15" x2="21" y2="33"
                                            stroke="#FFFFFF" stroke-width="3" stroke-linecap="round"/>
                                    </svg>

                                    <br><br>
                                    <font size="3"><b>Programming</b></font><br><br>
                                    <font size="2" color="#9FB3A5">
                                        C, C++, Java and Python for solving problems and building programs.
                                    </font>
                                </td>
                            </tr>
                        </table>
                    </td>

                    <!-- Card 2 -->
                    <td width="33%" bgcolor="#0D1A12">
                        <table cellpadding="10" width="100%">
                            <tr>
                                <td>
                                    <svg width="48" height="48" viewBox="0 0 48 48"
                                        xmlns="http://www.w3.org/2000/svg">
                                        <circle cx="24" cy="24" r="24" fill="#2FBF5E"/>
                                        <ellipse cx="24" cy="15" rx="10" ry="4"
                                            fill="none" stroke="#FFFFFF" stroke-width="2.5"/>
                                        <path d="M14,15 L14,32 C14,36 34,36 34,32 L34,15"
                                            fill="none" stroke="#FFFFFF" stroke-width="2.5"/>
                                        <path d="M14,23.5 C14,27.5 34,27.5 34,23.5"
                                            fill="none" stroke="#FFFFFF" stroke-width="2.5"/>
                                    </svg>

                                    <br><br>
                                    <font size="3"><b>Databases</b></font><br><br>
                                    <font size="2" color="#9FB3A5">
                                        SQL, MySQL and DBMS concepts for storing and managing data.
                                    </font>
                                </td>
                            </tr>
                        </table>
                    </td>

                    <!-- Card 3 -->
                    <td width="33%" bgcolor="#0D1A12">
                        <table cellpadding="10" width="100%">
                            <tr>
                                <td>
                                    <svg width="48" height="48" viewBox="0 0 48 48"
                                        xmlns="http://www.w3.org/2000/svg">
                                        <circle cx="24" cy="24" r="24" fill="#2FBF5E"/>
                                        <rect x="11" y="14" width="26" height="20" rx="3"
                                            fill="none" stroke="#FFFFFF" stroke-width="2.5"/>
                                        <line x1="11" y1="20" x2="37" y2="20"
                                            stroke="#FFFFFF" stroke-width="2.5"/>
                                        <circle cx="15" cy="17" r="1.2" fill="#FFFFFF"/>
                                        <circle cx="19" cy="17" r="1.2" fill="#FFFFFF"/>
                                    </svg>

                                    <br><br>
                                    <font size="3"><b>Web &amp; Tools</b></font><br><br>
                                    <font size="2" color="#9FB3A5">
                                        HTML, Git &amp; GitHub, VS Code and Linux basics.
                                    </font>
                                </td>
                            </tr>
                        </table>
                    </td>
                </tr>

                <tr valign="top">
                    <td bgcolor="#0D1A12">
                        <table cellpadding="10" width="100%">
                            <tr>
                                <td>
                                    <font size="3"><b>CS Fundamentals</b></font><br><br>
                                    <font size="2" color="#9FB3A5">
                                        Data structures &amp; algorithms, operating systems,
                                        computer networks, OOP.
                                    </font>
                                </td>
                            </tr>
                        </table>
                    </td>

                    <td bgcolor="#0D1A12">
                        <table cellpadding="10" width="100%">
                            <tr>
                                <td>
                                    <font size="3"><b>Soft Skills</b></font><br><br>
                                    <font size="2" color="#9FB3A5">
                                        Problem solving, teamwork, communication and time management.
                                    </font>
                                </td>
                            </tr>
                        </table>
                    </td>

                    <td bgcolor="#0D1A12">
                        <table cellpadding="10" width="100%">
                            <tr>
                                <td>
                                    <font size="3"><b>Exploring</b></font><br><br>
                                    <font size="2" color="#9FB3A5">
                                        Full-stack development, machine learning basics and cloud fundamentals.
                                    </font>
                                </td>
                            </tr>
                        </table>
                    </td>
                </tr>
            </table>
        </td>

        <!-- Feature panel -->
        <td width="38%" align="center" bgcolor="#0D1A12">
            <table cellpadding="16" width="100%">
                <tr>
                    <td align="center">
                        <svg width="200" height="170" viewBox="0 0 200 170"
                            xmlns="http://www.w3.org/2000/svg">
                            <defs>
                                <radialGradient id="orb" cx="0.35" cy="0.3" r="0.8">
                                    <stop offset="0" stop-color="#B6F7C9"/>
                                    <stop offset="0.5" stop-color="#2FBF5E"/>
                                    <stop offset="1" stop-color="#0B3D20"/>
                                </radialGradient>
                            </defs>

                            <circle cx="100" cy="85" r="68" fill="url(#orb)"/>
                            <path d="M40,70 Q100,20 160,70" fill="none"
                                stroke="#0B3D20" stroke-width="5" opacity="0.6"/>
                            <path d="M32,95 Q100,45 168,95" fill="none"
                                stroke="#0B3D20" stroke-width="5" opacity="0.6"/>
                            <path d="M38,120 Q100,70 162,120" fill="none"
                                stroke="#0B3D20" stroke-width="5" opacity="0.6"/>
                        </svg>

                        <br>

                        <font size="4"><b>Where Learning<br>Meets Practice</b></font>
                        <br><br>

                        <font size="2" color="#9FB3A5">
                            Every project is a chance to grow, test ideas and write better code.
                        </font>

                        <br><br>

                        <table bgcolor="#2FBF5E" cellpadding="10" cellspacing="0">
                            <tr>
                                <td>
                                    <a href="#contact">
                                        <font color="#FFFFFF" size="2">
                                            <b>Work with me &rarr;</b>
                                        </font>
                                    </a>
                                </td>
                            </tr>
                        </table>
                    </td>
                </tr>
            </table>
        </td>
    </tr>
</table>

<hr width="92%" color="#16261C">

<!-- ============ EDUCATION ============ -->

<a name="education" id="education"></a>

<table width="92%" align="center" cellpadding="20" cellspacing="0">
    <tr valign="top">
        <td width="30%">
            <font size="6"><b>My Education</b></font>
        </td>

        <td width="70%">
            <font size="2" color="#9FB3A5">
                Building a strong foundation in computer science through my
                engineering degree.
            </font>
        </td>
    </tr>
</table>

<table width="92%" align="center" cellpadding="0" cellspacing="12">
    <tr valign="top">
        <td width="65%" bgcolor="#0D1A12">
            <table cellpadding="24" width="100%">
                <tr valign="middle">
                    <td width="60%">
                        <font size="4">
                            <b>B.E. Computer Science<br>and Engineering</b>
                        </font>
                        <br><br>

                        <font size="2" color="#9FB3A5">
                            Saveetha Engineering College<br>
                            Currently in 3rd Year
                        </font>

                        <br><br>

                        <a href="#contact">
                            <font size="2" color="#3DDC6B">Get in touch &rarr;</font>
                        </a>
                    </td>

                    <td width="40%" align="center">
                        <!-- Graduation cap illustration -->
                        <svg width="150" height="120" viewBox="0 0 150 120"
                            xmlns="http://www.w3.org/2000/svg">
                            <polygon points="75,15 140,45 75,75 10,45" fill="#2FBF5E"/>
                            <path d="M38,58 L38,85 C38,100 112,100 112,85 L112,58 L75,75 Z"
                                fill="#1E8A47"/>
                            <line x1="136" y1="48" x2="136" y2="88"
                                stroke="#9CF0B5" stroke-width="3"/>
                            <circle cx="136" cy="92" r="5" fill="#9CF0B5"/>
                        </svg>
                    </td>
                </tr>
            </table>
        </td>

        <td width="35%" bgcolor="#0D1A12" align="center">
            <table cellpadding="24" width="100%">
                <tr>
                    <td align="center">
                        <!-- Sound-wave style graphic -->
                        <svg width="170" height="110" viewBox="0 0 170 110"
                            xmlns="http://www.w3.org/2000/svg">
                            <g stroke="#3DDC6B" stroke-width="5" stroke-linecap="round">
                                <line x1="10" y1="45" x2="10" y2="65"/>
                                <line x1="30" y1="30" x2="30" y2="80"/>
                                <line x1="50" y1="15" x2="50" y2="95"/>
                                <line x1="70" y1="35" x2="70" y2="75"/>
                                <line x1="90" y1="8" x2="90" y2="102"/>
                                <line x1="110" y1="28" x2="110" y2="82"/>
                                <line x1="130" y1="18" x2="130" y2="92"/>
                                <line x1="150" y1="40" x2="150" y2="70"/>
                            </g>
                        </svg>

                        <br>

                        <font size="2" color="#9FB3A5">
                            Always learning. Always building.
                        </font>
                    </td>
                </tr>
            </table>
        </td>
    </tr>
</table>

<br>

<!-- ============ CONTACT ============ -->

<a name="contact" id="contact"></a>

<table width="92%" align="center" bgcolor="#0D1A12" cellpadding="34" cellspacing="0">
    <tr valign="middle">
        <td width="60%">
            <font size="6">
                <b>
                    Let's Build Something<br>
                    Great <font color="#3DDC6B">Together</font>
                </b>
            </font>

            <br><br>

            <font size="2" color="#9FB3A5">
                Open to internships, projects and collaborations. Send me a message
                and I'll get back to you.
            </font>
        </td>

        <td width="40%" align="center">
            <table bgcolor="#2FBF5E" cellpadding="14" cellspacing="0">
                <tr>
                    <td align="center">
                        <a href="mailto:janz.xx2007@gmail.com">
                            <font color="#FFFFFF">
                                <b>&#9993; janz.xx2007@gmail.com</b>
                            </font>
                        </a>
                    </td>
                </tr>
            </table>
        </td>
    </tr>
</table>

<br>

<hr width="92%" color="#16261C">

<p align="center">
    <font size="2" color="#6F8777">
        &copy; 2026 Janani &bull; Saveetha Engineering College
    </font>
</p>

</font>
</body>
</html>
```

**style.css**
```
/* ============ GENERAL STYLING ============ */

* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    background-color: #050A07;
    color: #FFFFFF;
    font-family: Arial, Helvetica, sans-serif;
}

/* ============ LINKS ============ */

a {
    color: #3DDC6B;
    text-decoration: none;
    transition: color 0.3s ease;
}

a:visited {
    color: #3DDC6B;
}

a:hover {
    color: #9CF0B5;
}

a:active {
    color: #9CF0B5;
}

/* ============ BUTTON HOVER EFFECT ============ */

table[bgcolor="#2FBF5E"] {
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

table[bgcolor="#2FBF5E"]:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(47, 191, 94, 0.22);
}

/* ============ RESPONSIVE DESIGN ============ */

@media (max-width: 768px) {

    body {
        overflow-x: hidden;
    }

    table[width="92%"] {
        width: 96% !important;
    }

    table {
        max-width: 100%;
    }

    td {
        overflow-wrap: anywhere;
    }

    svg {
        max-width: 100%;
        height: auto;
    }
}

/* ============ REDUCED MOTION ============ */

@media (prefers-reduced-motion: reduce) {

    html {
        scroll-behavior: auto;
    }

    *,
    *::before,
    *::after {
        transition-duration: 0.01ms !important;
    }
}
```
## OUTPUT
<img width="1907" height="1072" alt="Screenshot 2026-12-02 140334" src="https://github.com/user-attachments/assets/6b0976dd-9472-4c94-8def-498c0b199197" />
<img width="1852" height="1067" alt="Screenshot 2026-12-02 140327" src="https://github.com/user-attachments/assets/7d708ed4-059f-4c00-bf79-f54d8566fa5b" />
<img width="1912" height="1087" alt="Screenshot 2026-12-02 140347" src="https://github.com/user-attachments/assets/b90c98d9-d256-4265-b65c-03da85b6413d" />


## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
