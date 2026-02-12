<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Body of Fire | Igor Josifov</title>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600&family=Montserrat:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }

```
    body {
        background: #000;
        color: #fff;
        font-family: 'Montserrat', sans-serif;
        overflow-x: hidden;
    }

    /* Hero Section */
    .hero {
        position: relative;
        height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        background: linear-gradient(135deg, #0a0a0a 0%, #1a0e0e 100%);
    }

    .hero-video {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        object-fit: cover;
        opacity: 0.4;
        filter: brightness(0.7);
    }

    .hero-content {
        position: relative;
        z-index: 10;
        text-align: center;
        padding: 0 20px;
        max-width: 1000px;
    }

    .hero-title {
        font-family: 'Cormorant Garamond', serif;
        font-size: clamp(48px, 8vw, 120px);
        font-weight: 300;
        letter-spacing: 8px;
        margin-bottom: 20px;
        text-transform: uppercase;
        background: linear-gradient(135deg, #ffd700, #ff8c00, #ffd700);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        animation: shimmer 3s infinite;
    }

    @keyframes shimmer {
        0%, 100% { background-position: 0% 50%; }
        50% { background-position: 100% 50%; }
    }

    .hero-subtitle {
        font-size: clamp(16px, 2.5vw, 24px);
        font-weight: 300;
        letter-spacing: 4px;
        margin-bottom: 15px;
        color: #ccc;
    }

    .hero-location {
        font-size: clamp(12px, 1.8vw, 16px);
        letter-spacing: 3px;
        color: #ffd700;
        margin-bottom: 40px;
        text-transform: uppercase;
    }

    .scroll-indicator {
        position: absolute;
        bottom: 40px;
        left: 50%;
        transform: translateX(-50%);
        font-size: 12px;
        letter-spacing: 2px;
        color: rgba(255,255,255,0.5);
        animation: bounce 2s infinite;
    }

    @keyframes bounce {
        0%, 100% { transform: translateX(-50%) translateY(0); }
        50% { transform: translateX(-50%) translateY(-10px); }
    }

    /* Story Section */
    .story {
        padding: 100px 20px;
        background: #0a0a0a;
        text-align: center;
    }

    .section-label {
        font-size: 11px;
        letter-spacing: 4px;
        color: #ffd700;
        margin-bottom: 20px;
        text-transform: uppercase;
    }

    .story-title {
        font-family: 'Cormorant Garamond', serif;
        font-size: clamp(32px, 5vw, 56px);
        font-weight: 300;
        margin-bottom: 40px;
        line-height: 1.3;
    }

    .story-text {
        max-width: 800px;
        margin: 0 auto 30px;
        font-size: clamp(15px, 2vw, 18px);
        line-height: 1.9;
        color: #ccc;
        font-weight: 300;
    }

    .highlight {
        color: #ffd700;
        font-weight: 400;
    }

    /* Video Grid */
    .video-grid {
        padding: 80px 20px;
        background: #050505;
    }

    .grid-container {
        max-width: 1200px;
        margin: 0 auto;
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: 30px;
    }

    .video-wrapper {
        position: relative;
        padding-bottom: 177.78%; /* 9:16 aspect ratio for shorts */
        background: #1a1a1a;
        border-radius: 8px;
        overflow: hidden;
        transition: transform 0.3s ease;
    }

    .video-wrapper:hover {
        transform: translateY(-5px);
    }

    .video-wrapper iframe {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        border: none;
    }

    /* CTA Section */
    .cta-section {
        padding: 100px 20px;
        background: linear-gradient(135deg, #1a0e0e 0%, #0a0a0a 100%);
        text-align: center;
    }

    .cta-title {
        font-family: 'Cormorant Garamond', serif;
        font-size: clamp(28px, 4vw, 42px);
        margin-bottom: 50px;
        font-weight: 300;
    }

    .cta-grid {
        max-width: 900px;
        margin: 0 auto;
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 20px;
    }

    .cta-button {
        padding: 25px 30px;
        background: transparent;
        border: 2px solid #ffd700;
        color: #ffd700;
        font-size: 13px;
        letter-spacing: 2.5px;
        text-transform: uppercase;
        text-decoration: none;
        display: block;
        transition: all 0.4s ease;
        font-weight: 600;
        position: relative;
        overflow: hidden;
    }

    .cta-button::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 100%;
        height: 100%;
        background: #ffd700;
        transition: left 0.4s ease;
        z-index: -1;
    }

    .cta-button:hover::before {
        left: 0;
    }

    .cta-button:hover {
        color: #000;
        transform: translateY(-3px);
        box-shadow: 0 10px 30px rgba(255, 215, 0, 0.3);
    }

    .cta-button.primary {
        background: #ffd700;
        color: #000;
    }

    .cta-button.primary::before {
        background: #fff;
    }

    /* Footer */
    .footer {
        padding: 60px 20px;
        background: #000;
        text-align: center;
        border-top: 1px solid #222;
    }

    .footer-title {
        font-size: 11px;
        letter-spacing: 3px;
        color: #666;
        margin-bottom: 15px;
        text-transform: uppercase;
    }

    .footer-links {
        display: flex;
        justify-content: center;
        gap: 30px;
        flex-wrap: wrap;
        margin-bottom: 30px;
    }

    .footer-link {
        color: #ffd700;
        text-decoration: none;
        font-size: 13px;
        letter-spacing: 2px;
        transition: color 0.3s;
    }

    .footer-link:hover {
        color: #fff;
    }

    .footer-contact {
        font-size: 12px;
        color: #888;
        line-height: 2;
    }

    .footer-contact a {
        color: #ffd700;
        text-decoration: none;
    }

    @media (max-width: 768px) {
        .video-wrapper {
            padding-bottom: 177.78%;
        }
        
        .cta-grid {
            grid-template-columns: 1fr;
        }
    }
</style>
```

</head>
<body>

```
<!-- HERO SECTION -->
<section class="hero">
    <video class="hero-video" autoplay muted loop playsinline>
        <source src="https://player.vimeo.com/progressive_redirect/playback/1047711111/rendition/720p/file.mp4?loc=external" type="video/mp4">
    </video>
    <div class="hero-content">
        <h1 class="hero-title">Body of Fire</h1>
        <p class="hero-subtitle">A 25-Year Archive Reunited</p>
        <p class="hero-location">Macedonian Embassy • Paris • December 2025 – March 2026</p>
    </div>
    <div class="scroll-indicator">↓ SCROLL TO EXPLORE</div>
</section>

<!-- STORY SECTION -->
<section class="story">
    <div class="section-label">The Journey</div>
    <h2 class="story-title">600 Recovered Works.<br>25 Years of Mastery.<br>One Historic Exhibition.</h2>
    <p class="story-text">
        After a <span class="highlight">transformative 8-year journey</span>, artist Igor Josifov has reunited with his life's work—over 600 pieces created using his signature <span class="highlight">fire-reflection technique</span>, a method he alone has mastered over 25 years.
    </p>
    <p class="story-text">
        From translucent glass sculptures to monumental murals, these works capture <span class="highlight">light where shadow once lived</span>—a testament to resilience, transformation, and the enduring power of art.
    </p>
    <p class="story-text">
        Now on view at the Embassy of the Republic of North Macedonia in Paris, <span class="highlight">Body of Fire</span> represents not just an exhibition, but a once-in-a-lifetime cultural landmark.
    </p>
</section>

<!-- VIDEO GRID -->
<section class="video-grid">
    <div class="section-label" style="text-align: center; margin-bottom: 50px;">Witness the Art</div>
    <div class="grid-container">
        <div class="video-wrapper">
            <iframe src="https://www.youtube.com/embed/7gUQ9qDA9MU" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
        </div>
        <div class="video-wrapper">
            <iframe src="https://www.youtube.com/embed/itHhjQbrFXg" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
        </div>
        <div class="video-wrapper">
            <iframe src="https://www.youtube.com/embed/ixUi8OMkePs" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
        </div>
    </div>
</section>

<!-- CTA SECTION -->
<section class="cta-section">
    <h2 class="cta-title">Experience Body of Fire</h2>
    <div class="cta-grid">
        <a href="mailto:info@igorjosifov.org?cc=studio.igorjosifov@gmail.com&subject=Private%20Viewing%20Request%20-%20Body%20of%20Fire&body=Hello,%0D%0A%0D%0AI%20would%20like%20to%20schedule%20a%20private%20viewing%20of%20the%20Body%20of%20Fire%20exhibition%20in%20Paris.%0D%0A%0D%0APreferred%20dates:%0D%0ANumber%20of%20guests:%0D%0A%0D%0AThank%20you" class="cta-button primary">Schedule Private Viewing</a>
        
        <a href="https://igorjosifov.org/art-collect-shop" target="_blank" class="cta-button">Collect Original Sculptures</a>
        
        <a href="mailto:info@igorjosifov.org?cc=studio.igorjosifov@gmail.com&subject=Commission%20Inquiry%20-%20Igor%20Josifov&body=Hello,%0D%0A%0D%0AI%20am%20interested%20in%20commissioning%20a%20custom%20work.%0D%0A%0D%0AProject%20type:%0D%0ALocation:%0D%0ATimeline:%0D%0A%0D%0AThank%20you" class="cta-button">Commission Custom Work</a>
        
        <a href="https://www.artfire.store/" target="_blank" class="cta-button">Limited Edition Prints</a>
        
        <a href="https://igorjosifov.org/call-to-action" target="_blank" class="cta-button">Support the Documentary</a>
        
        <a href="https://igorjosifov.org/" target="_blank" class="cta-button">Explore Full Portfolio</a>
    </div>
    <p style="margin-top: 40px; font-size: 12px; color: #888; letter-spacing: 2px;">PATRONAGE DEADLINE: APRIL 1, 2026</p>
</section>

<!-- FOOTER -->
<footer class="footer">
    <div class="footer-title">Igor Josifov Studio</div>
    <div class="footer-links">
        <a href="https://igorjosifov.org/" target="_blank" class="footer-link">Official Website</a>
        <a href="https://igorjosifov.org/igor-josifov" target="_blank" class="footer-link">Biography</a>
        <a href="https://igorjosifov.org/exhibitions" target="_blank" class="footer-link">CV</a>
        <a href="https://igorjosifov.org/blogart-reviews" target="_blank" class="footer-link">Press</a>
    </div>
    <div class="footer-contact">
        <a href="mailto:info@igorjosifov.org">info@igorjosifov.org</a> • 
        <a href="mailto:studio.igorjosifov@gmail.com">studio.igorjosifov@gmail.com</a><br>
        +389 76 46 646
    </div>
</footer>
```

</body>
</html>
