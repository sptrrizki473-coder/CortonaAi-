<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>CortanaAi - Design Assistant</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, sans-serif;
            background: #f5f7fb;
            color: #1e293b;
            line-height: 1.5;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        /* Header / Hero */
        .hero {
            text-align: center;
            padding: 40px 20px;
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            border-radius: 32px;
            margin-bottom: 40px;
            color: white;
        }

        .hero h1 {
            font-size: 2.2rem;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .hero p {
            font-size: 1.1rem;
            opacity: 0.9;
            margin-bottom: 24px;
        }

        .btn-primary {
            background: #3b82f6;
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 40px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 4px 12px rgba(59,130,246,0.3);
        }

        .btn-primary:hover {
            background: #2563eb;
            transform: translateY(-2px);
        }

        /* Steps */
        .steps {
            display: flex;
            flex-wrap: wrap;
            gap: 24px;
            justify-content: center;
            margin-bottom: 50px;
        }

        .card {
            background: white;
            border-radius: 28px;
            padding: 24px;
            flex: 1;
            min-width: 220px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.03);
            transition: 0.2s;
            border: 1px solid #eef2ff;
        }

        .card:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 30px -12px rgba(0,0,0,0.1);
        }

        .card h3 {
            font-size: 1.5rem;
            margin-bottom: 12px;
        }

        .card p {
            color: #334155;
            margin-bottom: 16px;
        }

        .badge {
            background: #eef2ff;
            color: #1e40af;
            padding: 6px 14px;
            border-radius: 40px;
            font-size: 0.8rem;
            font-weight: 500;
            display: inline-block;
        }

        /* Pricing */
        .pricing {
            display: flex;
            flex-wrap: wrap;
            gap: 24px;
            margin: 50px 0;
            justify-content: center;
        }

        .price-card {
            background: white;
            border-radius: 32px;
            padding: 28px;
            flex: 1;
            min-width: 260px;
            border: 1px solid #e2e8f0;
            transition: 0.2s;
        }

        .price-card h2 {
            font-size: 2rem;
            color: #0f172a;
        }

        .price-card .price {
            font-size: 2rem;
            font-weight: 800;
            margin: 16px 0;
        }

        /* Blog grid */
        .blog-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 24px;
            margin: 40px 0;
        }

        .blog-item {
            background: white;
            border-radius: 24px;
            padding: 20px;
            flex: 1;
            min-width: 220px;
            border: 1px solid #eef2ff;
        }

        footer {
            text-align: center;
            margin-top: 50px;
            padding: 30px;
            background: white;
            border-radius: 32px;
            border: 1px solid #eef2ff;
        }

        button {
            background: #0f172a;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 40px;
            font-weight: 500;
            cursor: pointer;
        }

        .ai-chat-link {
            margin-top: 30px;
            text-align: center;
        }

        .ai-chat-link a {
            background: #10b981;
            color: white;
            text-decoration: none;
            padding: 12px 28px;
            border-radius: 40px;
            font-weight: 600;
            display: inline-block;
        }

        @media (max-width: 700px) {
            .hero h1 { font-size: 1.6rem; }
            body { padding: 12px; }
        }
    </style>
</head>
<body>
<div class="container">
    <div class="hero">
        <h1>
            🧠 CortanaAi
            <span style="background: #3b82f6; padding: 4px 12px; border-radius: 40px; font-size: 0.9rem;">Design Assistant Pro</span>
        </h1>
        <p>Unlock your creative potential. Seamlessly generate, customize, and perfect your designs with cutting-edge AI.</p>
        <button class="btn-primary" id="getStartedBtn">✨ Get Started →</button>
    </div>

    <div class="steps">
        <div class="card">
            <h3>1. 📤 Upload Brief</h3>
            <p>Share your project brief and submit for prompt review.</p>
            <span class="badge">AI-powered</span>
        </div>
        <div class="card">
            <h3>2. 🎨 Generate Designs</h3>
            <p>Select style & colors. Generate up to 5 unique designs today.</p>
            <span class="badge">Advanced AI</span>
        </div>
        <div class="card">
            <h3>3. ✨ Refine Creation</h3>
            <p>Fine-tune using AI suggestions. Get up to 10% off any order.</p>
            <span class="badge">Smart edits</span>
        </div>
    </div>

    <h2 style="margin: 20px 0 10px;">💎 Affordable Plans for Every Need</h2>
    <div class="pricing">
        <div class="price-card">
            <h2>Basic</h2>
            <div class="price">$0<span style="font-size: 1rem;">/month</span></div>
            <p>✔ 6 generated designs<br>✔ Customization tools<br>✔ Standard templates<br>✔ 3 graphics/month</p>
            <button class="plan-btn" data-plan="Basic">Choose Basic</button>
        </div>
        <div class="price-card">
            <h2>Advanced</h2>
            <div class="price">$14.99<span style="font-size: 1rem;">/month</span></div>
            <p>✔ 12 generated designs<br>✔ Full customization tools<br>✔ Premium templates<br>✔ Customizable prompts<br>✔ Priority support</p>
            <button class="plan-btn" data-plan="Advanced">Choose Advanced</button>
        </div>
        <div class="price-card">
            <h2>Pro</h2>
            <div class="price">$29.99<span style="font-size: 1rem;">/month</span></div>
            <p>✔ All features included<br>✔ Custom AI solutions<br>✔ Advanced analytics<br>✔ Secure cloud storage</p>
            <button class="plan-btn" data-plan="Pro">Go Pro 🔥</button>
        </div>
    </div>

    <h2 style="margin: 40px 0 10px;">📰 Stay Inspired</h2>
    <div class="blog-grid">
        <div class="blog-item">
            <strong>Apr 8, 2022</strong>
            <p>Starting and Growing a Career in Web Design</p>
        </div>
        <div class="blog-item">
            <strong>4th annual</strong>
            <p>Create a Landing Page That Performs Great</p>
        </div>
        <div class="blog-item">
            <strong>Mar 15, 2022</strong>
            <p>How Can Designers Prepare for the Future?</p>
        </div>
    </div>

    <footer>
        <h3>✨ Start Your Design Journey Today</h3>
        <p style="margin: 12px 0;">Sign up now and experience AI-driven design software for yourself.</p>
        <button id="footerCta">Get Started →</button>
    </footer>

    <div class="ai-chat-link">
        <a href="cortana_chat.html">💬 Buka CortanaAi Chat (AI asli) →</a>
    </div>
</div>

<script>
    document.getElementById('getStartedBtn')?.addEventListener('click', () => alert('🚀 Memulai sesi desain! (nanti connect ke AI chat)'));
    document.getElementById('footerCta')?.addEventListener('click', () => alert('✨ Daftar sekarang untuk trial AI design'));
    const planBtns = document.querySelectorAll('.plan-btn');
    planBtns.forEach(btn => {
        btn.addEventListener('click', (e) => {
            alert(`✅ Kamu memilih paket ${btn.getAttribute('data-plan')}. Lanjut ke pembayaran (demo)`);
        });
    });
</script>
</body>
</html>
