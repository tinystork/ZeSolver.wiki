  ______     _____       _                
 |___  /    / ____|     | |               
    / / ___| (___   ___ | |_   _____ _ __ 
   / / / _ \\___ \ / _ \| \ \ / / _ \ '__|
  / /_|  __/____) | (_) | |\ V /  __/ |   
 /_____\___|_____/ \___/|_| \_/ \___|_|   
                                          
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Avec grand plaisir 😄 Voici une version prête à publier dans ton <strong>Wiki GitHub</strong> (<code inline="">Home.md</code> ou <code inline="">About-ZeSolver.md</code>) :</p>
<hr>
<h1>🧩 ZeSolver — The Astrometric Engine of the ZeSoftware Suite</h1>
<p><strong>ZeSolver</strong> is the astrometric core of the ZeSoftware ecosystem — the same toolkit powering <strong>ZeMosaic</strong>, <strong>ZeSeestarStacker</strong>, and other modules designed to process astronomical images efficiently on both CPU and GPU.</p>
<hr>
<h2>🚀 What ZeSolver Does</h2>
<p>ZeSolver performs <strong>WCS (World Coordinate System) resolution</strong> on astronomical images.<br>
In simpler terms, it finds <em>where each pixel of your image belongs in the sky</em>.</p>
<p>Once a valid WCS header is attached, your image knows:</p>
<ul>
<li>
<p>its <strong>RA/DEC center</strong> (right ascension and declination),</p>
</li>
<li>
<p>its <strong>field of view</strong>,</p>
</li>
<li>
<p>its <strong>pixel scale and rotation</strong>,</p>
</li>
<li>
<p>and its <strong>projection model</strong> relative to celestial coordinates.</p>
</li>
</ul>
<p>This information is essential for:</p>
<ul>
<li>
<p><strong>Mosaic construction</strong> (aligning multiple overlapping fields),</p>
</li>
<li>
<p><strong>Photometric normalization</strong> (matching brightness between tiles),</p>
</li>
<li>
<p><strong>Catalog matching</strong> (e.g. Gaia, Tycho-2, or Pan-STARRS cross-references),</p>
</li>
<li>
<p>and overall <strong>astrometric accuracy</strong> in scientific imaging workflows.</p>
</li>
</ul>
<hr>
<h2>🧠 How It Works</h2>
<p>ZeSolver currently relies on <strong>ASTAP star databases</strong>, but implements its own logic for:</p>
<ul>
<li>
<p>Pre-filtering images (rejecting over/underexposed frames),</p>
</li>
<li>
<p>Batch solving with <strong>multi-thread control</strong> (avoiding Windows dialog deadlocks),</p>
</li>
<li>
<p>Automatic retry using adaptive search radius and plate scale hints,</p>
</li>
<li>
<p>JSON and FITS header output for direct integration with ZeMosaic.</p>
</li>
</ul>
<p>A <strong>blind-solve module</strong> (<code inline="">zeblindsolver</code>) is under development, aiming to provide<br>
a fully standalone Python-based solver using only the ASTAP catalogs as reference data.</p>
<hr>
<h2>⚙️ Typical Workflow</h2>
<ol>
<li>
<p><strong>Run ZeSolver first</strong> on your light frames.<br>
Each image will get a valid WCS solution stored in its FITS header.</p>
</li>
<li>
<p><strong>Then open ZeMosaic Filter</strong> or ZeAnalyser — they’ll detect the WCS automatically.</p>
</li>
<li>
<p><strong>Proceed to debayering and stacking</strong>: ZeMosaic won’t need to call ASTAP again,<br>
making the process faster and free of annoying pop-ups.</p>
</li>
</ol>
<hr>
<h2>🧩 Why It Matters</h2>
<p>WCS resolution can’t be skipped or compressed — it’s the foundation of any mosaic.<br>
By decoupling this step from ZeMosaic’s main workflow, ZeSolver:</p>
<ul>
<li>
<p>avoids thread conflicts with ASTAP’s CLI,</p>
</li>
<li>
<p>eliminates Windows “Access violation” or “Abort” pop-ups,</p>
</li>
<li>
<p>enables <strong>pre-solved datasets</strong> ready for large-scale mosaic building.</p>
</li>
</ul>
<hr>
<h2>💡 Summary</h2>

Feature | Description
-- | --
Purpose | Solves astronomical images to attach WCS metadata
Dependency | Uses ASTAP star databases (no GUI required)
Output | FITS with WCS header + optional JSON summary
Integration | Directly used by ZeMosaic, ZeSeestarStacker, ZeAnalyser
OS support | Windows, Linux (via WSL or native Python)
Status | Pre-release (“Pre-Realising” 😄) — functional and improving


<hr>
<blockquote>
<p><em>“Because every pixel deserves to know where it lives in the sky.”</em><br>
— <strong>Tinystork, Lord of the Butter Knives</strong></p>
</blockquote>

</body>
</html>