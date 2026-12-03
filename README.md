# palette-studio
Color palette generator website with interactive tools

<html>
<head>
<title>ColorCraft - Color Palette Generator</title>

<style>

/* ================= GENERAL CSS ================= */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f7f7fc;
    color: #25243a;
    line-height: 1.6;
}

header {
    background: white;
    padding: 18px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    box-shadow: 0 2px 12px #0000000d;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #6c63ff;
}

nav {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
}

nav button {
    background: transparent;
    border: none;
    padding: 9px 12px;
    cursor: pointer;
    font-size: 14px;
    font-weight: bold;
    color: #555;
}

nav button:hover,
nav button.active {
    color: #6c63ff;
}

.page {
    display: none;
    min-height: 75vh;
}

.page.active {
    display: block;
}

.container {
    width: 90%;
    max-width: 1150px;
    margin: auto;
    padding: 45px 0;
}

h1, h2, h3 {
    font-weight: bold;
}

p {
    color: #777;
}

.section-title {
    text-align: center;
    margin-bottom: 35px;
}

.section-title h1 {
    font-size: 38px;
    margin-bottom: 10px;
}

.section-title span {
    color: #6c63ff;
}

/* ================= BUTTONS ================= */

.btn {
    display: inline-block;
    background: #6c63ff;
    color: white;
    border: none;
    border-radius: 8px;
    padding: 13px 20px;
    margin: 8px 5px 8px 0;
    cursor: pointer;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.btn:hover {
    background: #5046df;
    transform: translateY(-2px);
}

.btn-light {
    background: white;
    color: #6c63ff;
    border: 1px solid #6c63ff;
}

/* ================= HOME PAGE ================= */

.hero {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 35px;
    padding: 85px 8%;
    background: linear-gradient(120deg, #f0efff, #ffffff);
}

.hero-content {
    flex: 1;
}

.hero h1 {
    font-size: clamp(38px, 5vw, 60px);
    line-height: 1.2;
    margin: 15px 0;
}

.hero h1 span {
    color: #6c63ff;
}

.hero p {
    font-size: 17px;
    margin-bottom: 20px;
}

.hero-colors {
    flex: 1;
    display: flex;
    height: 260px;
    overflow: hidden;
    border-radius: 18px;
    box-shadow: 0 12px 35px #0002;
}

.hero-colors div {
    flex: 1;
}

.features {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    margin-top: 30px;
}

.card {
    background: white;
    flex: 1 1 240px;
    padding: 25px;
    border-radius: 13px;
    border: 1px solid #e9e9f0;
    box-shadow: 0 5px 15px #00000008;
}

.card h3 {
    margin-bottom: 10px;
}

/* ================= GENERATOR PAGE ================= */

.generator-box {
    background: white;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 5px 20px #0000000c;
}

.palette {
    display: flex;
    gap: 10px;
}

.color-item {
    flex: 1;
    min-width: 0;
}

.swatch {
    height: 220px;
    border-radius: 10px 10px 0 0;
}

.color-info {
    border: 1px solid #eee;
    padding: 9px 3px;
    display: flex;
    justify-content: space-around;
    align-items: center;
    gap: 3px;
    font-size: 11px;
}

.color-info button {
    border: none;
    background: none;
    color: #6c63ff;
    cursor: pointer;
    font-weight: bold;
}

.locked {
    color: #e65b91 !important;
}

.controls {
    text-align: center;
    margin-top: 25px;
}

.status {
    margin: 15px 0;
    color: #5148df;
    font-weight: bold;
}

/* ================= EXPLORE PAGE ================= */

.toolbar {
    display: flex;
    gap: 12px;
    margin-bottom: 25px;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 8px;
    margin: 8px 0 15px;
    font-family: inherit;
}

.palette-strip {
    display: flex;
    height: 85px;
    overflow: hidden;
    border-radius: 9px;
    margin: 15px 0;
}

.palette-strip span {
    flex: 1;
}

/* ================= COLOR THEORY ================= */

.sample-colors {
    display: flex;
    height: 75px;
    margin: 15px 0;
    border-radius: 8px;
    overflow: hidden;
}

.sample-colors span {
    flex: 1;
}

table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    margin: 25px 0;
}

th, td {
    padding: 14px;
    border: 1px solid #ddd;
    text-align: left;
}

th {
    background: #6c63ff;
    color: white;
}

ol {
    padding-left: 25px;
    margin: 15px 0;
}

li {
    margin: 8px 0;
}

/* ================= ABOUT PAGE ================= */

.contact-box {
    max-width: 650px;
    background: white;
    padding: 30px;
    margin: 30px auto;
    border-radius: 15px;
    box-shadow: 0 5px 20px #0000000c;
}

.contact-box label {
    display: block;
    font-weight: bold;
}

footer {
    text-align: center;
    padding: 25px;
    background: white;
    border-top: 1px solid #eee;
    color: #777;
    margin-top: 30px;
}

/* ================= RESPONSIVE DESIGN ================= */

@media(max-width: 750px) {

    header {
        flex-direction: column;
        gap: 12px;
    }

    nav {
        justify-content: center;
    }

    .hero {
        flex-direction: column;
        padding: 50px 6%;
    }

    .hero-colors {
        width: 100%;
        min-height: 180px;
    }

    .palette {
        flex-wrap: wrap;
    }

    .color-item {
        flex: 1 1 28%;
    }

    .swatch {
        height: 130px;
    }

    .toolbar {
        flex-direction: column;
    }

    .section-title h1 {
        font-size: 29px;
    }

    table {
        font-size: 12px;
    }
}

</style>
</head>

<body>

<!-- ================= HEADER / NAVIGATION ================= -->

<header>

    <div class="logo">◈ ColorCraft</div>

    <nav>
        <button class="active" onclick="showPage('home',this)">Home</button>
        <button onclick="showPage('generator',this)">Generator</button>
        <button onclick="showPage('explore',this)">Explore</button>
        <button onclick="showPage('theory',this)">Color Theory</button>
        <button onclick="showPage('about',this)">About</button>
    </nav>

</header>


<!-- ================= PAGE 1: HOME ================= -->

<main>

<section id="home" class="page active">

    <div class="hero">

        <div class="hero-content">

            <p style="color:#6c63ff;font-weight:bold;">
                YOUR CREATIVE COLOR STUDIO
            </p>

            <h1>
                Find Colors That
                <span>Work Beautifully.</span>
            </h1>

            <p>
                Create stunning color combinations, preview
                beautiful palettes and copy HEX color codes
                in just a few clicks.
            </p>

            <button class="btn"
            onclick="showPage('generator')">
                Create Palette →
            </button>

            <button class="btn btn-light"
            onclick="showPage('explore')">
                Explore Palettes
            </button>

        </div>

        <div class="hero-colors">
            <div style="background:#F4A7A7"></div>
            <div style="background:#F7D794"></div>
            <div style="background:#63C7B2"></div>
            <div style="background:#547AA5"></div>
            <div style="background:#52406B"></div>
        </div>

    </div>

    <div class="container">

        <div class="section-title">
            <h1>Everything You Need</h1>
            <p>Simple tools for creative color combinations.</p>
        </div>

        <div class="features">

            <article class="card">
                <h3>🎨 Generate Colors</h3>
                <p>Generate beautiful random color combinations.</p>
            </article>

            <article class="card">
                <h3>👁 Preview Palettes</h3>
                <p>Preview colors together before using them.</p>
            </article>

            <article class="card">
                <h3>📋 Copy HEX Codes</h3>
                <p>Copy color codes instantly with one click.</p>
            </article>

            <article class="card">
                <h3>❤️ Save Favorites</h3>
                <p>Save your favorite palettes for future use.</p>
            </article>

        </div>

    </div>

</section>


<!-- ================= PAGE 2: GENERATOR ================= -->

<section id="generator" class="page">

    <div class="container">

        <div class="section-title">
            <h1>Color Palette <span>Generator</span></h1>
            <p>Generate your own beautiful color combinations.</p>
        </div>

        <div class="generator-box">

            <div class="palette" id="paletteStage">

                <div class="color-item">
                    <div class="swatch" style="background:#F28482"></div>
                    <div class="color-info">
                        <b class="hex">#F28482</b>
                        <button onclick="toggleLock(this)">🔓</button>
                        <button onclick="copyColor(this)">Copy</button>
                    </div>
                </div>

                <div class="color-item">
                    <div class="swatch" style="background:#F6BD60"></div>
                    <div class="color-info">
                        <b class="hex">#F6BD60</b>
                        <button onclick="toggleLock(this)">🔓</button>
                        <button onclick="copyColor(this)">Copy</button>
                    </div>
                </div>

                <div class="color-item">
                    <div class="swatch" style="background:#84A59D"></div>
                    <div class="color-info">
                        <b class="hex">#84A59D</b>
                        <button onclick="toggleLock(this)">🔓</button>
                        <button onclick="copyColor(this)">Copy</button>
                    </div>
                </div>

                <div class="color-item">
                    <div class="swatch" style="background:#F7EDE2"></div>
                    <div class="color-info">
                        <b class="hex">#F7EDE2</b>
                        <button onclick="toggleLock(this)">🔓</button>
                        <button onclick="copyColor(this)">Copy</button>
                    </div>
                </div>

                <div class="color-item">
                    <div class="swatch" style="background:#3D405B"></div>
                    <div class="color-info">
                        <b class="hex">#3D405B</b>
                        <button onclick="toggleLock(this)">🔓</button>
                        <button onclick="copyColor(this)">Copy</button>
                    </div>
                </div>

            </div>

            <div class="controls">

                <button class="btn" onclick="generatePalette()">
                    ↻ Generate New Palette
                </button>

                <button class="btn btn-light" onclick="savePalette()">
                    ♡ Save Palette
                </button>

                <button class="btn btn-light" onclick="copyAll()">
                    📋 Copy All Codes
                </button>

            </div>

            <p id="generatorStatus" class="status"></p>

        </div>

        <h2 style="margin-top:35px;">Your Saved Palettes</h2>

        <div id="savedPalettes" class="features">
        </div>

    </div>

</section>


<!-- ================= PAGE 3: EXPLORE ================= -->

<section id="explore" class="page">

    <div class="container">

        <div class="section-title">
            <h1>Explore <span>Palettes</span></h1>
            <p>Discover different color combinations.</p>
        </div>

        <div class="toolbar">

            <input type="search" id="searchInput"
            placeholder="Search palettes..."
            oninput="filterPalettes()">

            <select id="moodFilter" onchange="filterPalettes()">
                <option value="all">All Categories</option>
                <option value="warm">Warm</option>
                <option value="cool">Cool</option>
                <option value="nature">Nature</option>
                <option value="soft">Soft</option>
            </select>

        </div>

        <div class="features" id="exploreGrid">

            <article class="card explore-card"
            data-name="sunset glow" data-mood="warm">

                <h3>Sunset Glow</h3>

                <div class="palette-strip">
                    <span style="background:#FF6B6B"></span>
                    <span style="background:#F7B267"></span>
                    <span style="background:#F79D65"></span>
                    <span style="background:#843B62"></span>
                    <span style="background:#621940"></span>
                </div>

                <button class="btn"
                onclick="copyPalette([
                '#FF6B6B','#F7B267','#F79D65','#843B62','#621940'
                ])">
                    Copy Codes
                </button>

            </article>


            <article class="card explore-card"
            data-name="ocean breeze" data-mood="cool">

                <h3>Ocean Breeze</h3>

                <div class="palette-strip">
                    <span style="background:#05668D"></span>
                    <span style="background:#028090"></span>
                    <span style="background:#00A896"></span>
                    <span style="background:#02C39A"></span>
                    <span style="background:#F0F3BD"></span>
                </div>

                <button class="btn"
                onclick="copyPalette([
                '#05668D','#028090','#00A896','#02C39A','#F0F3BD'
                ])">
                    Copy Codes
                </button>

            </article>


            <article class="card explore-card"
            data-name="forest walk" data-mood="nature">

                <h3>Forest Walk</h3>

                <div class="palette-strip">
                    <span style="background:#344E41"></span>
                    <span style="background:#3A5A40"></span>
                    <span style="background:#588157"></span>
                    <span style="background:#A3B18A"></span>
                    <span style="background:#DAD7CD"></span>
                </div>

                <button class="btn"
                onclick="copyPalette([
                '#344E41','#3A5A40','#588157','#A3B18A','#DAD7CD'
                ])">
                    Copy Codes
                </button>

            </article>


            <article class="card explore-card"
            data-name="soft lavender" data-mood="soft">

                <h3>Soft Lavender</h3>

                <div class="palette-strip">
                    <span style="background:#E0B1CB"></span>
                    <span style="background:#BE95C4"></span>
                    <span style="background:#9F86C0"></span>
                    <span style="background:#7B6DAB"></span>
                    <span style="background:#5D576B"></span>
                </div>

                <button class="btn"
                onclick="copyPalette([
                '#E0B1CB','#BE95C4','#9F86C0','#7B6DAB','#5D576B'
                ])">
                    Copy Codes
                </button>

            </article>

        </div>

        <p id="exploreStatus" class="status"></p>

    </div>

</section>


<!-- ================= PAGE 4: COLOR THEORY ================= -->

<section id="theory" class="page">

    <div class="container">

        <div class="section-title">
            <h1>Understand <span>Color Theory</span></h1>
            <p>Learn how different colors work together.</p>
        </div>

        <div class="features">

            <article class="card">
                <h3>Complementary Colors</h3>

                <div class="sample-colors">
                    <span style="background:#E63946"></span>
                    <span style="background:#457B9D"></span>
                </div>

                <p>Colors opposite each other on the color wheel.</p>
            </article>

            <article class="card">
                <h3>Analogous Colors</h3>

                <div class="sample-colors">
                    <span style="background:#FFADAD"></span>
                    <span style="background:#FFD6A5"></span>
                    <span style="background:#FDFFB6"></span>
                </div>

                <p>Colors located next to each other on the color wheel.</p>
            </article>

            <article class="card">
                <h3>Triadic Colors</h3>

                <div class="sample-colors">
                    <span style="background:#264653"></span>
                    <span style="background:#E9C46A"></span>
                    <span style="background:#E76F51"></span>
                </div>

                <p>Three colors equally spaced on the color wheel.</p>
            </article>

        </div>

        <h2>Color Harmony Guide</h2>

        <table>

            <thead>
                <tr>
                    <th>Color Type</th>
                    <th>Meaning</th>
                    <th>Usage</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>Complementary</td>
                    <td>Opposite colors</td>
                    <td>High contrast designs</td>
                </tr>

                <tr>
                    <td>Analogous</td>
                    <td>Neighboring colors</td>
                    <td>Calm designs</td>
                </tr>

                <tr>
                    <td>Triadic</td>
                    <td>Three balanced colors</td>
                    <td>Creative designs</td>
                </tr>
            </tbody>

        </table>

        <h2>Steps to Create a Palette</h2>

        <ol>
            <li>Choose your main color.</li>
            <li>Select supporting colors.</li>
            <li>Check color contrast.</li>
            <li>Preview your combination.</li>
            <li>Save your final palette.</li>
        </ol>

        <div class="card">

            <h2>XML Validation Demonstration</h2>

            <p>
                Check the well-formed structure of the XML
                palette data embedded in this project.
            </p>

            <button class="btn" onclick="checkXML()">
                Validate XML
            </button>

            <p id="xmlStatus" class="status"></p>

        </div>

    </div>

</section>


<!-- ================= PAGE 5: ABOUT ================= -->

<section id="about" class="page">

    <div class="container">

        <div class="section-title">
            <h1>About <span>ColorCraft</span></h1>
            <p>Color makes ideas visible.</p>
        </div>

        <div class="card">

            <h2>About Our Project</h2>

            <p>
                ColorCraft is a Color Palette Generator website
                developed as a Web Technology Lab project.
            </p>

            <p>
                It allows users to generate random color
                combinations, preview palettes, copy HEX
                color codes and save their favorite palettes.
            </p>

            <p>
                This project demonstrates HTML5, CSS3,
                JavaScript, DOM manipulation, form validation
                and XML.
            </p>

        </div>

        <div class="contact-box">

            <h2>Contact Us</h2>

            <form id="contactForm" onsubmit="return validateForm(event)">

                <label for="name">Full Name</label>
                <input type="text" id="name"
                placeholder="Enter your name" required>

                <label for="email">Email Address</label>
                <input type="email" id="email"
                placeholder="Enter your email" required>

                <label for="message">Your Message</label>
                <textarea id="message" rows="5"
                placeholder="Write your message" required></textarea>

                <button type="submit" class="btn">
                    Submit
                </button>

                <p id="formStatus" class="status"></p>

            </form>

        </div>

    </div>

</section>

</main>


<!-- ================= FOOTER ================= -->

<footer>
    <p>© 2026 ColorCraft | Web Technology Lab Project</p>
    <p>Designed with HTML5, CSS3 and JavaScript.</p>
</footer>


<!-- ================= JAVASCRIPT ================= -->

<script>

// 1. PAGE NAVIGATION

function showPage(pageId, button) {

    document.querySelectorAll(".page").forEach(page => {
        page.classList.remove("active");
    });

    document.getElementById(pageId).classList.add("active");

    document.querySelectorAll("nav button").forEach(btn => {
        btn.classList.remove("active");
    });

    if (button) {
        button.classList.add("active");
    } else {
        document.querySelectorAll("nav button").forEach(btn => {
            if (btn.textContent.toLowerCase() ===
                (pageId === "theory" ? "color theory" : pageId)) {
                btn.classList.add("active");
            }
        });
    }

    window.scrollTo({top: 0, behavior: "smooth"});
}


// 2. RANDOM HEX COLOR GENERATOR

function randomHex() {

    return "#" + Math.floor(Math.random() * 16777215)
    .toString(16).padStart(6, "0").toUpperCase();

}


// 3. GENERATE COLOR PALETTE

function generatePalette() {

    const tiles = document.querySelectorAll(".color-item");

    tiles.forEach(tile => {

        const lock = tile.querySelector(".color-info button");

        if (lock.classList.contains("locked")) {
            return;
        }

        const color = randomHex();

        tile.querySelector(".swatch").style.background = color;

        tile.querySelector(".hex").textContent = color;

    });

    document.getElementById("generatorStatus").textContent =
    "New color palette generated successfully!";

}


// 4. LOCK / UNLOCK COLORS

function toggleLock(button) {

    button.classList.toggle("locked");

    button.textContent =
    button.classList.contains("locked") ? "🔒" : "🔓";

}


// 5. COPY INDIVIDUAL COLOR

async function copyColor(button) {

    const color = button.parentElement.querySelector(".hex").textContent;

    try {

        await navigator.clipboard.writeText(color);

        document.getElementById("generatorStatus").textContent =
        color + " copied successfully!";

    } catch(error) {

        document.getElementById("generatorStatus").textContent =
        "Copy unavailable. Color code: " + color;

    }

}


// 6. COPY ALL COLORS

async function copyAll() {

    const colors = [...document.querySelectorAll("#paletteStage .hex")]
    .map(item => item.textContent);

    try {

        await navigator.clipboard.writeText(colors.join(", "));

        document.getElementById("generatorStatus").textContent =
        "All HEX codes copied successfully!";

    } catch(error) {

        document.getElementById("generatorStatus").textContent =
        "Copy unavailable: " + colors.join(", ");

    }

}


// 7. SAVE PALETTE USING LOCAL STORAGE

function savePalette() {

    const colors = [...document.querySelectorAll("#paletteStage .hex")]
    .map(item => item.textContent);

    let saved = JSON.parse(
        localStorage.getItem("colorcraftSaved") || "[]"
    );

    saved.unshift(colors);

    saved = saved.slice(0, 15);

    localStorage.setItem(
        "colorcraftSaved",
        JSON.stringify(saved)
    );

    renderSaved();

    document.getElementById("generatorStatus").textContent =
    "Your palette has been saved successfully!";

}


// 8. DISPLAY SAVED PALETTES

function renderSaved() {

    const holder = document.getElementById("savedPalettes");

    if (!holder) return;

    const saved = JSON.parse(
        localStorage.getItem("colorcraftSaved") || "[]"
    );

    if (saved.length === 0) {

        holder.innerHTML = "<p>No saved palettes yet.</p>";

        return;

    }

    holder.innerHTML = saved.map((colors, index) => `

        <article class="card">

            <h3>Saved Palette ${index + 1}</h3>

            <div class="palette-strip">

                ${colors.map(color =>
                    `<span style="background:${color}"></span>`
                ).join("")}

            </div>

            <p>${colors.join(" | ")}</p>

        </article>

    `).join("");

}


// 9. SEARCH AND FILTER PALETTES

function filterPalettes() {

    const search = document.getElementById("searchInput")
    .value.toLowerCase();

    const mood = document.getElementById("moodFilter").value;

    document.querySelectorAll(".explore-card").forEach(card => {

        const nameMatch = card.dataset.name.includes(search);

        const moodMatch =
        mood === "all" || card.dataset.mood === mood;

        card.style.display =
        nameMatch && moodMatch ? "block" : "none";

    });

}


// 10. COPY EXPLORE PALETTE

async function copyPalette(colors) {

    try {

        await navigator.clipboard.writeText(colors.join(", "));

        document.getElementById("exploreStatus").textContent =
        "Palette copied successfully!";

    } catch(error) {

        document.getElementById("exploreStatus").textContent =
        "Copy unavailable: " + colors.join(", ");

    }

}


// 11. CONTACT FORM VALIDATION

function validateForm(event) {

    event.preventDefault();

    const name = document.getElementById("name").value.trim();

    const email = document.getElementById("email").value.trim();

    const message = document.getElementById("message").value.trim();

    const status = document.getElementById("formStatus");

    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    if (name.length < 2) {

        status.textContent = "Please enter a valid name.";

        return false;

    }

    if (!emailPattern.test(email)) {

        status.textContent = "Please enter a valid email address.";

        return false;

    }

    if (message.length < 10) {

        status.textContent =
        "Message must contain at least 10 characters.";

        return false;

    }

    status.textContent =
    "Thank you " + name + "! Form submitted successfully (demo).";

    event.target.reset();

    return false;

}


// 12. XML DATA AND VALIDATION

const xmlData = `<?xml version="1.0" encoding="UTF-8"?>

<colorPalettes>

    <palette id="P001" name="Sunset Glow" mood="warm">

        <color hex="#FF6B6B"/>
        <color hex="#F7B267"/>
        <color hex="#F79D65"/>
        <color hex="#843B62"/>
        <color hex="#621940"/>

    </palette>

    <palette id="P002" name="Ocean Breeze" mood="cool">

        <color hex="#05668D"/>
        <color hex="#028090"/>
        <color hex="#00A896"/>
        <color hex="#02C39A"/>
        <color hex="#F0F3BD"/>

    </palette>

    <palette id="P003" name="Forest Walk" mood="nature">

        <color hex="#344E41"/>
        <color hex="#3A5A40"/>
        <color hex="#588157"/>
        <color hex="#A3B18A"/>
        <color hex="#DAD7CD"/>

    </palette>

</colorPalettes>`;


function checkXML() {

    const parser = new DOMParser();

    const xml = parser.parseFromString(
        xmlData,
        "application/xml"
    );

    const error = xml.querySelector("parsererror");

    const status = document.getElementById("xmlStatus");

    if (error) {

        status.textContent = "XML is not well-formed.";

    } else {

        const count = xml.querySelectorAll("palette").length;

        status.textContent =
        "Success! XML is well-formed and contains " +
        count + " palette records.";

    }

}


// 13. INITIALIZE WEBSITE

document.addEventListener("DOMContentLoaded", function() {

    renderSaved();

});

</script>

</body>
</html>
