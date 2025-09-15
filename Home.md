<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>【警告】このAI講座を受けないでください | たった2,000円で人生が変わるAI塾</title>
    <meta name="description" content="AI初心者向けオンライン講座。たった2,000円で学べるAIスキルで収入アップを実現。1,247名が受講済み、85%が収入アップ達成。">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Hiragino Sans', 'ヒラギノ角ゴシック', 'Meiryo', sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            overflow-x: hidden;
        }
        
        /* ===== HERO SECTION ===== */
        .hero-section {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 20px;
            background: linear-gradient(45deg, #1a1a2e, #16213e, #0f3460);
            color: white;
            position: relative;
            overflow: hidden;
        }
        
        .hero-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><defs><pattern id="grain" width="100" height="100" patternUnits="userSpaceOnUse"><circle cx="20" cy="20" r="1" fill="%23ffffff" opacity="0.03"/><circle cx="80" cy="40" r="1" fill="%23ffffff" opacity="0.03"/><circle cx="40" cy="80" r="1" fill="%23ffffff" opacity="0.03"/></pattern></defs><rect width="100%" height="100%" fill="url(%23grain)"/></svg>') repeat;
            animation: float 20s infinite linear;
        }
        
        @keyframes float {
            0% { transform: translate(0, 0); }
            100% { transform: translate(-100px, -100px); }
        }
        
        .hero-content {
            max-width: 800px;
            z-index: 2;
            position: relative;
        }
        
        .warning-badge {
            display: inline-block;
            background: #ff4757;
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(255, 71, 87, 0.3);
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .main-headline {
            font-size: 3.5rem;
            font-weight: 900;
            margin-bottom: 40px;
            text-shadow: 2px 2px 10px rgba(0,0,0,0.3);
            line-height: 1.2;
        }
        
        .conditions-list {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 40px;
            margin: 40px 0;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .conditions-intro {
            font-size: 1.5rem;
            margin-bottom: 25px;
            color: #ffd700;
        }
        
        .condition-item {
            font-size: 1.3rem;
            padding: 15px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
        }
        
        .condition-item:last-child {
            border-bottom: none;
        }
        
        .condition-item::before {
            content: '×';
            color: #ff4757;
            font-size: 2rem;
            font-weight: bold;
            margin-right: 15px;
        }
        
        .final-warning {
            font-size: 1.8rem;
            color: #ff6b6b;
            font-weight: bold;
            margin: 30px 0;
        }
        
        .cta-section {
            margin-top: 50px;
        }
        
        .cta-text {
            font-size: 1.4rem;
            margin-bottom: 30px;
            color: #ffd700;
        }
        
        .cta-button {
            display: inline-block;
            background: linear-gradient(45deg, #ff6b6b, #ee5a52);
            color: white;
            padding: 20px 60px;
            border: none;
            border-radius: 50px;
            font-size: 1.5rem;
            font-weight: bold;
            text-decoration: none;
            box-shadow: 0 15px 35px rgba(255, 107, 107, 0.4);
            transition: all 0.3s ease;
            cursor: pointer;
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
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: left 0.5s;
        }
        
        .cta-button:hover::before {
            left: 100%;
        }
        
        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 20px 40px rgba(255, 107, 107, 0.6);
        }
        
        .close-option {
            position: fixed;
            top: 30px;
            right: 30px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            border: 2px solid rgba(255, 255, 255, 0.3);
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            transition: all 0.3s ease;
            z-index: 1000;
        }
        
        .close-option:hover {
            background: rgba(255, 255, 255, 0.2);
            border-color: rgba(255, 255, 255, 0.5);
        }
        
        /* ===== CONTENT SECTIONS ===== */
        .content-section {
            padding: 80px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .section-white {
            background: #ffffff;
            color: #333;
        }
        
        .section-gray {
            background: #f8f9fa;
            color: #333;
        }
        
        .section-dark {
            background: #1a1a2e;
            color: white;
        }
        
        .section-title {
            font-size: 2.5rem;
            font-weight: bold;
            text-align: center;
            margin-bottom: 60px;
            line-height: 1.3;
        }
        
        /* ===== BENEFITS SECTION ===== */
        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
            margin-top: 50px;
        }
        
        .benefit-card {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            position: relative;
            overflow: hidden;
        }
        
        .benefit-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(45deg, #667eea, #764ba2);
        }
        
        .benefit-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 50px rgba(0,0,0,0.15);
        }
        
        .benefit-icon {
            font-size: 4rem;
            margin-bottom: 20px;
            display: block;
        }
        
        .benefit-title {
            font-size: 1.8rem;
            font-weight: bold;
            margin-bottom: 20px;
            color: #1a1a2e;
        }
        
        .benefit-description {
            font-size: 1.1rem;
            line-height: 1.6;
            color: #666;
        }
        
        /* ===== STATS SECTION ===== */
        .stats-highlight {
            text-align: center;
            padding: 80px 20px;
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            position: relative;
            overflow: hidden;
        }
        
        .stats-highlight::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="25" cy="25" r="2" fill="white" opacity="0.1"/><circle cx="75" cy="75" r="2" fill="white" opacity="0.1"/></svg>') repeat;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
        }
        
        .stat-item {
            text-align: center;
            padding: 20px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            backdrop-filter: blur(10px);
        }
        
        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            display: block;
            margin-bottom: 10px;
            color: #ffd700;
        }
        
        .stat-label {
            font-size: 1.1rem;
        }
        
        /* ===== CURRICULUM SECTION ===== */
        .curriculum-timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .curriculum-timeline::before {
            content: '';
            position: absolute;
            left: 30px;
            top: 0;
            bottom: 0;
            width: 2px;
            background: linear-gradient(to bottom, #667eea, #764ba2);
        }
        
        .curriculum-item {
            background: white;
            padding: 30px;
            border-radius: 15px;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            position: relative;
            margin-left: 60px;
            transition: transform 0.3s ease;
        }
        
        .curriculum-item:hover {
            transform: translateX(10px);
        }
        
        .curriculum-item::before {
            content: '';
            position: absolute;
            left: -30px;
            top: 50%;
            transform: translateY(-50%);
            width: 20px;
            height: 20px;
            background: #667eea;
            border-radius: 50%;
            border: 4px solid white;
            box-shadow: 0 0 0 3px #667eea;
        }
        
        .curriculum-step {
            font-size: 1.1rem;
            color: #667eea;
            font-weight: bold;
            margin-bottom: 10px;
        }
        
        .curriculum-title {
            font-size: 1.5rem;
            font-weight: bold;
            margin-bottom: 15px;
            color: #1a1a2e;
        }
        
        .curriculum-content {
            font-size: 1rem;
            color: #666;
            line-height: 1.6;
        }
        
        /* ===== TESTIMONIALS SECTION ===== */
        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }
        
        .testimonial-card {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            position: relative;
            transition: transform 0.3s ease;
        }
        
        .testimonial-card:hover {
            transform: translateY(-5px);
        }
        
        .testimonial-card::before {
            content: '"';
            position: absolute;
            top: -10px;
            left: 20px;
            font-size: 4rem;
            color: #667eea;
            opacity: 0.3;
        }
        
        .testimonial-quote {
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 20px;
            color: #333;
            font-style: italic;
        }
        
        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(45deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 1.2rem;
        }
        
        .author-info {
            flex: 1;
        }
        
        .author-name {
            font-weight: bold;
            color: #1a1a2e;
            margin-bottom: 5px;
        }
        
        .author-details {
            font-size: 0.9rem;
            color: #666;
        }
        
        /* ===== FINAL CTA SECTION ===== */
        .final-cta-content {
            max-width: 600px;
            margin: 0 auto;
            font-size: 1.3rem;
            line-height: 1.8;
            margin-bottom: 50px;
        }
        
        .final-cta-content p {
            margin-bottom: 30px;
        }
        
        .choice-positive {
            color: #4CAF50;
            margin-bottom: 20px;
        }
        
        .choice-negative {
            color: #ff6b6b;
            margin-bottom: 30px;
        }
        
        .choice-conclusion {
            color: #ffd700;
            font-weight: bold;
            font-size: 1.5rem;
        }
        
        /* ===== RESPONSIVE DESIGN ===== */
        @media (max-width: 768px) {
            .main-headline {
                font-size: 2.5rem;
            }
            
            .conditions-intro {
                font-size: 1.3rem;
            }
            
            .condition-item {
                font-size: 1.1rem;
            }
            
            .final-warning {
                font-size: 1.4rem;
            }
            
            .cta-text {
                font-size: 1.2rem;
            }
            
            .cta-button {
                padding: 18px 40px;
                font-size: 1.3rem;
            }
            
            .benefits-grid {
                grid-template-columns: 1fr;
            }
            
            .curriculum-item {
                margin-left: 40px;
            }
            
            .testimonials-grid {
                grid-template-columns: 1fr;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .stats-grid {
                grid-template-columns: 1fr;
            }
            
            .final-cta-content {
                font-size: 1.1rem;
            }
        }
        
        @media (max-width: 480px) {
            .main-headline {
                font-size: 2rem;
            }
            
            .curriculum-item {
                margin-left: 20px;
            }
            
            .curriculum-timeline::before {
                left: 10px;
            }
            
            .curriculum-item::before {
                left: -10px;
            }
        }
        
        /* ===== ANIMATIONS ===== */
        .reveal-animation {
            opacity: 0;
            animation: revealUp 1s ease forwards;
        }
        
        @keyframes revealUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .delay-1 { animation-delay: 0.2s; }
        .delay-2 { animation-delay: 0.4s; }
        .delay-3 { animation-delay: 0.6s; }
        .delay-4 { animation-delay: 0.8s; }
        .delay-5 { animation-delay: 1s; }
        
        .fade-in-up {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.6s ease;
        }
        
        .fade-in-up.visible {
            opacity: 1;
            transform: translateY(0);
        }
        
        /* ===== SCROLL INDICATOR ===== */
        .scroll-indicator {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            color: white;
            font-size: 2rem;
            animation: bounce 2s infinite;
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {
                transform: translateX(-50%) translateY(0);
            }
            40% {
                transform: translateX(-50%) translateY(-10px);
            }
            60% {
                transform: translateX(-50%) translateY(-5px);
            }
        }
    </style>
</head>
<body>
    <!-- 閉じるオプション -->
    <div class="close-option" onclick="window.close()">
        ページを閉じる ×
    </div>
    
    <!-- ヒーローセクション -->
    <section class="hero-section">
        <div class="hero-content">
            <div class="warning-badge reveal-animation">【重要な警告】</div>
            
            <h1 class="main-headline reveal-animation delay-1">
                このAI講座を<br>
                受けないでください
            </h1>
            
            <div class="conditions-list reveal-animation delay-2">
                <p class="conditions-intro">もしあなたが...</p>
                
                <div class="condition-item">
                    今の生活に100%満足している
                </div>
                
                <div class="condition-item">
                    年収アップに興味がない
                </div>
                
                <div class="condition-item">
                    新しいことを学ぶ時間がない
                </div>
            </div>
            
            <p class="final-warning reveal-animation delay-3">
                なら絶対に登録しないでください
            </p>
            
            <div class="cta-section reveal-animation delay-4">
                <p class="cta-text">
                    ↓本気で人生を変えたい人だけ↓
                </p>
                
                <a href="#benefits" class="cta-button">
                    続きを読む
                </a>
            </div>
        </div>
        
        <div class="scroll-indicator">↓</div>
    </section>

    <!-- メリットセクション -->
    <section id="benefits" class="content-section section-gray">
        <h2 class="section-title fade-in-up">でも、もしあなたが本気なら...</h2>
        
        <div class="benefits-grid">
            <div class="benefit-card fade-in-up">
                <span class="benefit-icon">💰</span>
                <h3 class="benefit-title">たった2,000円で人生が変わる</h3>
                <p class="benefit-description">
                    コーヒー1杯分の価格で、AIスキルという一生モノの武器を手に入れられます。一度学べば、あらゆる場面で活用でき、投資回収は最初の1週間で完了します。
                </p>
            </div>
            
            <div class="benefit-card fade-in-up">
                <span class="benefit-icon">📱</span>
                <h3 class="benefit-title">スマホ1台で完結</h3>
                <p class="benefit-description">
                    通勤時間、お昼休み、寝る前の15分...いつでもどこでも学習可能。忙しいあなたでも無理なく続けられる、完全オンライン型の学習システムです。
                </p>
            </div>
            
            <div class="benefit-card fade-in-up">
                <span class="benefit-icon">🎯</span>
                <h3 class="benefit-title">即実践で収入アップ</h3>
                <p class="benefit-description">
                    理論だけでなく、明日から使える実践的なテクニックが満載。受講生の85%が1ヶ月以内に副業収入を獲得。平均月収アップ額は12万円です。
                </p>
            </div>
        </div>
    </section>

    <!-- 実績ハイライト -->
    <section class="stats-highlight">
        <h2 class="section-title fade-in-up" style="color: white; margin-bottom: 50px;">受講生の驚きの変化</h2>
        <div class="stats-grid">
            <div class="stat-item fade-in-up">
                <span class="stat-number">1,247</span>
                <span class="stat-label">名が受講済み</span>
            </div>
            <div class="stat-item fade-in-up">
                <span class="stat-number">85%</span>
                <span class="stat-label">が収入アップ達成</span>
            </div>
            <div class="stat-item fade-in-up">
                <span class="stat-number">12万円</span>
                <span class="stat-label">平均月収アップ額</span>
            </div>
        </div>
    </section>

    <!-- カリキュラムセクション -->
    <section class="content-section section-white">
        <h2 class="section-title fade-in-up">完全初心者から収益化まで<br>7日間集中プログラム</h2>
        
        <div class="curriculum-timeline">
            <div class="curriculum-item fade-in-up">
                <div class="curriculum-step">DAY 1</div>
                <h3 class="curriculum-title">AI基礎理解</h3>
                <p class="curriculum-content">
                    「AIって何？」から始まり、ChatGPT、Claude、Geminiなど主要AIツールの特徴と使い分けを学習。専門用語は一切使わず、中学生でも理解できるレベルで解説します。
                </p>
            </div>
            
            <div class="curriculum-item fade-in-up">
                <div class="curriculum-step">DAY 2-3</div>
                <h3 class="curriculum-title">実践的プロンプト術</h3>
                <p class="curriculum-content">
                    AIを思い通りに動かす「魔法の言葉」を習得。ブログ記事作成、資料作成、アイデア出しなど、仕事で即使える35種類のプロンプトテンプレートを提供。
                </p>
            </div>
            
            <div class="curriculum-item fade-in-up">
                <div class="curriculum-step">DAY 4-5</div>
                <h3 class="curriculum-title">副業・収益化戦略</h3>
                <p class="curriculum-content">
                    AIスキルをお金に変える具体的手法を公開。ライティング代行、コンサルティング、デジタル商品販売など、初心者でも始められる5つの収益モデルを詳解。
                </p>
            </div>
            
            <div class="curriculum-item fade-in-up">
                <div class="curriculum-step">DAY 6-7</div>
                <h3 class="curriculum-title">継続収入の仕組み化</h3>
                <p class="curriculum-content">
                    一時的な収入ではなく、月10万円以上の安定収入を得るための仕組み作り。クライアント獲得法、価格設定、サービス設計まで包括的にサポート。
                </p>
            </div>
        </div>
    </section>

    <!-- お客様の声セクション -->
    <section class="content-section section-gray">
        <h2 class="section-title fade-in-up">受講生の声</h2>
        
        <div class="testimonials-grid">
            <div class="testimonial-card fade-in-up">
                <p class="testimonial-quote">
                    「パソコン音痴の私でも、たった1週間でChatGPTを使ったブログ代行で月8万円稼げるようになりました！今では本業の収入を超えそうです。」
                </p>
                <div class="testimonial-author">
                    <div class="author-avatar">田</div>
                    <div class="author-info">
                        <div class="author-name">田中 美香さん</div>
                        <div class="author-details">42歳・主婦 → 月収8万円達成</div>
                    </div>
                </div>
            </div>
            
            <div class="testimonial-card fade-in-up">
                <p class="testimonial-quote">
                    「AIなんて難しそうと思ってましたが、こんなに簡単だったんですね。営業資料作成が1/10の時間でできるようになり、残業がゼロに！」
                </p>
                <div class="testimonial-author">
                    <div class="author-avatar">佐</div>
                    <div class="author-info">
                        <div class="author-name">佐藤 健太さん</div>
                        <div class="author-details">35歳・会社員 → 業務効率10倍アップ</div>
                    </div>
                </div>
            </div>
            
            <div class="testimonial-card fade-in-up">
                <p class="testimonial-quote">
                    「定年後の不安がありましたが、AIコンサルタントとして月15万円の安定収入を得られています。人生100年時代の新しい働き方を見つけました。」
                </p>
                <div class="testimonial-author">
                    <div class="author-avatar">山</div>
                    <div class="author-info">
                        <div class="author-name">山田 一郎さん</div>
                        <div class="author-details">58歳・定年間近 → 月収15万円達成</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 最終CTA -->
    <section class="content-section section-dark" style="text-align: center;">
        <h2 class="section-title fade-in-up" style="color: white;">最後の質問です...</h2>
        
        <div class="final-cta-content fade-in-up">
            <p>あなたは1年後、</p>
            <p class="choice-positive">✓ AIを使いこなして収入アップした人になっていたいですか？</p>
            <p class="choice-negative">× それとも「あの時やっておけば...」と後悔している人になっていたいですか？</p>
            <p class="choice-conclusion">答えは明白ですよね</p>
        </div>
        
        <div class="cta-section fade-in-up">
            <p class="cta-text">↓人生を変える第一歩はここから↓</p>
            <a href="#" class="cta-button" onclick="handleCTA()">今すぐLINE登録（無料）</a>
        </div>
    </section>

    <!-- フッター -->
    <footer style="background: #000; color: #666; text-align: center; padding: 40px 20px; font-size: 0.9rem;">
        <p>&copy; 2024 AIオンライン塾. All rights reserved.</p>
        <p style="margin-top: 10px;">特定商取引法に基づく表記 | プライバシーポリシー</p>
    </footer>

    <!-- JavaScript -->
    <script>
        // LINE登録処理
        function handleCTA() {
            // 実際のLINE登録URLまたはフォーム処理をここに実装
            const lineURL = 'https://line.me/R/ti/p/@your-line-id'; // 実際のLINE URLに置き換え
            
            // 確認ダイアログ
            if (confirm('LINE公式アカウントに移動して、無料登録を開始しますか？')) {
                // 実際の運用時はこちらを有効にする
                // window.open(lineURL, '_blank');
                
                // デモ用アラート
                alert('LINE登録ページに遷移します。\n\n実際の運用時は、ここに正しいLINE URLを設定してください。\n\nライン登録後の流れ：\n1. 自動挨拶メッセージ\n2. AI講座の詳細案内\n3. 特典の配布\n4. 決済リンクの送付');
            }
        }
        
        // スムーズスクロール
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
        
        // スクロールアニメーション
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -100px 0px'
        };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);
        
        // ページ読み込み後の処理
        document.addEventListener('DOMContentLoaded', () => {
            // フェードインアニメーション対象を観察
            const animatedElements = document.querySelectorAll('.fade-in-up');
            animatedElements.forEach(el => {
                observer.observe(el);
            });
            
            // 初期表示アニメーション
            const revealElements = document.querySelectorAll('.reveal-animation');
            revealElements.forEach((el, index) => {
                setTimeout(() => {
                    el.style.animationPlayState = 'running';
                }, index * 200);
            });
            
            // 統計数字のカウントアップアニメーション
            const countUpNumbers = () => {
                const statNumbers = document.querySelectorAll('.stat-number');
                
                statNumbers.forEach(stat => {
                    const target = parseInt(stat.textContent.replace(/[^0-9]/g, ''));
                    const suffix = stat.textContent.replace(/[0-9]/g, '');
                    let current = 0;
                    const increment = target / 50;
                    const timer = setInterval(() => {
                        current += increment;
                        if (current >= target) {
                            stat.textContent = target + suffix;
                            clearInterval(timer);
                        } else {
                            stat.textContent = Math.floor(current) + suffix;
                        }
                    }, 50);
                });
            };
            
            // 統計セクションが見えたらカウントアップ開始
            const statsSection = document.querySelector('.stats-highlight');
            const statsObserver = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        countUpNumbers();
                        statsObserver.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.5 });
            
            if (statsSection) {
                statsObserver.observe(statsSection);
            }
        });
        
        // パフォーマンス最適化：画像の遅延読み込み
        if ('IntersectionObserver' in window) {
            const imageObserver = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const img = entry.target;
                        img.src = img.dataset.src;
                        img.classList.remove('lazy');
                        imageObserver.unobserve(img);
                    }
                });
            });
            
            document.querySelectorAll('img[data-src]').forEach(img => {
                imageObserver.observe(img);
            });
        }
        
        // フォーム送信処理（今後の拡張用）
        function submitForm(formData) {
            // フォームデータをサーバーに送信する処理
            console.log('Form submitted:', formData);
            
            // Google Analytics等のトラッキングコード
            if (typeof gtag !== 'undefined') {
                gtag('event', 'conversion', {
                    'send_to': 'AW-CONVERSION_ID/CONVERSION_LABEL',
                    'value': 2000,
                    'currency': 'JPY'
                });
            }
            
            // Facebook Pixel等のトラッキングコード
            if (typeof fbq !== 'undefined') {
                fbq('track', 'Lead');
            }
        }
        
        // ページ離脱防止（オプション）
        let hasInteracted = false;
        document.addEventListener('click', () => {
            hasInteracted = true;
        }, { once: true });
        
        window.addEventListener('beforeunload', (e) => {
            if (!hasInteracted) {
                e.preventDefault();
                e.returnValue = '本当にページを離れますか？このチャンスを逃すと後悔するかもしれません...';
            }
        });
        
        // スクロール進捗バー（オプション）
        function createProgressBar() {
            const progressBar = document.createElement('div');
            progressBar.style.cssText = `
                position: fixed;
                top: 0;
                left: 0;
                width: 0%;
                height: 4px;
                background: linear-gradient(45deg, #667eea, #764ba2);
                z-index: 9999;
                transition: width 0.3s ease;
            `;
            document.body.appendChild(progressBar);
            
            window.addEventListener('scroll', () => {
                const scrolled = (window.scrollY / (document.body.scrollHeight - window.innerHeight)) * 100;
                progressBar.style.width = scrolled + '%';
            });
        }
        
        // プログレスバーを有効にする場合はコメントアウトを外す
        // createProgressBar();
        
        // A/Bテスト用の設定（オプション）
        const abTestVariant = Math.random() < 0.5 ? 'A' : 'B';
        console.log('A/B Test Variant:', abTestVariant);
        
        // バリアントBの場合の変更例
        if (abTestVariant === 'B') {
            // CTAボタンの文言を変更
            document.querySelectorAll('.cta-button').forEach(btn => {
                if (btn.textContent.includes('LINE登録')) {
                    btn.textContent = '無料で今すぐ始める';
                }
            });
        }
        
        // エラーハンドリング
        window.addEventListener('error', (e) => {
            console.error('Page error:', e.error);
            // エラートラッキングサービスに送信
        });
        
        // レスポンシブ対応のための追加処理
        function handleResize() {
            const isMobile = window.innerWidth <= 768;
            
            // モバイル用の追加調整
            if (isMobile) {
                document.body.classList.add('mobile');
            } else {
                document.body.classList.remove('mobile');
            }
        }
        
        window.addEventListener('resize', handleResize);
        handleResize(); // 初回実行
        
        // PWA対応（オプション）
        if ('serviceWorker' in navigator) {
            window.addEventListener('load', () => {
                navigator.serviceWorker.register('/sw.js')
                    .then(registration => {
                        console.log('SW registered: ', registration);
                    })
                    .catch(registrationError => {
                        console.log('SW registration failed: ', registrationError);
                    });
            });
        }
    </script>
    
    <!-- Google Analytics（実装時に追加）-->
    <!--
    <script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'GA_MEASUREMENT_ID');
    </script>
    -->
    
    <!-- Facebook Pixel（実装時に追加）-->
    <!--
    <script>
        !function(f,b,e,v,n,t,s)
        {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
        n.callMethod.apply(n,arguments):n.queue.push(arguments)};
        if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
        n.queue=[];t=b.createElement(e);t.async=!0;
        t.src=v;s=b.getElementsByTagName(e)[0];
        s.parentNode.insertBefore(t,s)}(window, document,'script',
        'https://connect.facebook.net/en_US/fbevents.js');
        fbq('init', 'YOUR_PIXEL_ID');
        fbq('track', 'PageView');
    </script>
    <noscript><img height="1" width="1" style="display:none"
        src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"
    /></noscript>
    -->
    
    <!-- LINE Tag（実装時に追加）-->
    <!--
    <script>
        !function(a,e,f,g,b,c,d){a.LineTagObject=b,a[b]=a[b]||function(){(a[b].q=a[b].q||[]).push(arguments)},a[b].l=1*new Date,c=e.createElement(f),d=e.getElementsByTagName(f)[0],c.async=1,c.src=g,d.parentNode.insertBefore(c,d)}(window,document,"script","https://www.line-tag.net/st.js","ltag");
        ltag('config', 'LINE_TAG_ID');
        ltag('track', 'PageView');
    </script>
    -->

</body>
</html>
