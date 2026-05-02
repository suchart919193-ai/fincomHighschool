<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>สมรรถนะทางการเงิน (ม.1 - ม.3)</title>
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #1A365D;    /* Deep Blue */
            --secondary: #059669;  /* Emerald Green */
            --accent: #F59E0B;     /* Gold */
            --bg-color: #F8FAFC;   /* Light Gray/Blue */
            --text-dark: #1E293B;
            --text-light: #64748B;
            --white: #FFFFFF;
            --radius: 12px;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            --shadow-hover: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Sarabun', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-dark);
            line-height: 1.6;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 2rem 1.5rem;
        }

        /* 1. Header */
        header {
            text-align: center;
            margin-bottom: 3rem;
            animation: fadeInDown 0.8s ease-out;
        }

        .header-icon {
            display: inline-flex;
            justify-content: center;
            align-items: center;
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--primary), #2563EB);
            border-radius: 50%;
            margin-bottom: 1.5rem;
            box-shadow: var(--shadow);
        }

        .header-icon svg {
            width: 40px;
            height: 40px;
            fill: var(--white);
        }

        .badge-age {
            display: inline-block;
            background-color: var(--accent);
            color: var(--white);
            padding: 0.25rem 1rem;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 1rem;
        }

        h1 {
            color: var(--primary);
            font-size: 2.2rem;
            margin-bottom: 0.5rem;
            line-height: 1.2;
        }

        .subtitle {
            color: var(--text-light);
            font-size: 1.1rem;
            font-weight: 500;
        }

        /* 2. Financial Characteristics Card */
        .char-card {
            background: linear-gradient(135deg, var(--secondary), #10B981);
            color: var(--white);
            padding: 2rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            text-align: center;
            margin-bottom: 3rem;
            position: relative;
            overflow: hidden;
            animation: fadeInUp 0.8s ease-out 0.2s both;
        }

        .char-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 60%);
            transform: rotate(45deg);
        }

        .char-card h2 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            position: relative;
            z-index: 1;
        }

        .char-card p {
            font-size: 1.1rem;
            font-weight: 300;
            position: relative;
            z-index: 1;
        }

        /* 3. K-S-A Interactive Tabs */
        .ksa-section {
            background: var(--white);
            border-radius: var(--radius);
            padding: 2rem;
            box-shadow: var(--shadow);
            margin-bottom: 3rem;
            animation: fadeInUp 0.8s ease-out 0.4s both;
        }

        .tabs-header {
            display: flex;
            gap: 1rem;
            border-bottom: 2px solid var(--bg-color);
            margin-bottom: 2rem;
        }

        .tab-btn {
            flex: 1;
            background: none;
            border: none;
            padding: 1rem;
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--text-light);
            cursor: pointer;
            position: relative;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }

        .tab-btn::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 100%;
            height: 3px;
            background-color: var(--primary);
            transform: scaleX(0);
            transition: var(--transition);
        }

        .tab-btn.active {
            color: var(--primary);
        }

        .tab-btn.active::after {
            transform: scaleX(1);
        }

        .tab-btn svg {
            width: 20px;
            height: 20px;
            fill: currentColor;
        }

        .tab-content {
            display: none;
            animation: fadeIn 0.5s ease-out;
        }

        .tab-content.active {
            display: block;
        }

        .ksa-list {
            list-style: none;
        }

        .ksa-list li {
            padding: 1rem;
            background: var(--bg-color);
            margin-bottom: 0.8rem;
            border-radius: 8px;
            border-left: 4px solid var(--primary);
            display: flex;
            align-items: flex-start;
            gap: 1rem;
        }
        
        .tab-content#skills .ksa-list li { border-left-color: var(--secondary); }
        .tab-content#attitudes .ksa-list li { border-left-color: var(--accent); }

        .ksa-list li::before {
            content: '✓';
            color: var(--primary);
            font-weight: bold;
        }
        .tab-content#skills .ksa-list li::before { color: var(--secondary); }
        .tab-content#attitudes .ksa-list li::before { color: var(--accent); }

        /* 4. Sub-competency Section */
        .section-title {
            text-align: center;
            color: var(--primary);
            margin-bottom: 2rem;
            font-size: 1.8rem;
        }

        .accordion {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            margin-bottom: 3rem;
            animation: fadeInUp 0.8s ease-out 0.6s both;
        }

        .acc-item {
            background: var(--white);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            overflow: hidden;
            transition: var(--transition);
        }

        .acc-item:hover {
            box-shadow: var(--shadow-hover);
        }

        .acc-header {
            padding: 1.5rem;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--white);
            font-weight: 600;
            font-size: 1.1rem;
            color: var(--primary);
            user-select: none;
        }

        .acc-header .icon {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 30px;
            height: 30px;
            background: var(--bg-color);
            border-radius: 50%;
            transition: var(--transition);
        }

        .acc-item.active .acc-header .icon {
            transform: rotate(180deg);
            background: var(--primary);
            color: var(--white);
        }

        .acc-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.4s ease-in-out;
            background: #F8FAFC;
        }

        .acc-body {
            padding: 0 1.5rem 1.5rem 1.5rem;
            color: var(--text-dark);
            border-top: 1px solid rgba(0,0,0,0.05);
            margin-top: 0.5rem;
            padding-top: 1rem;
        }

        /* 5. Activity Ideas Section */
        .activities {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
            margin-bottom: 3rem;
            animation: fadeInUp 0.8s ease-out 0.8s both;
        }

        .activity-card {
            background: var(--white);
            padding: 2rem 1.5rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            text-align: center;
            transition: var(--transition);
            border-bottom: 4px solid var(--accent);
        }

        .activity-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-hover);
        }

        .act-icon {
            width: 60px;
            height: 60px;
            background: rgba(245, 158, 11, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
        }

        .act-icon svg {
            width: 30px;
            height: 30px;
            fill: var(--accent);
        }

        .activity-card h3 {
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .activity-card p {
            font-size: 0.95rem;
            color: var(--text-light);
        }

        /* 6. Key Message Banner */
        .key-message {
            background: var(--primary);
            color: var(--white);
            text-align: center;
            padding: 2rem;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            position: relative;
            overflow: hidden;
            animation: fadeInUp 0.8s ease-out 1s both;
        }

        .key-message::after {
            content: '🎯';
            position: absolute;
            font-size: 10rem;
            right: -2rem;
            bottom: -3rem;
            opacity: 0.1;
            transform: rotate(-15deg);
        }

        .key-message h2 {
            font-size: 1.6rem;
            font-weight: 600;
            position: relative;
            z-index: 1;
        }

        /* Animations */
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .tabs-header {
                flex-direction: column;
                gap: 0;
            }
            .tab-btn::after {
                left: -2px;
                bottom: 0;
                width: 3px;
                height: 100%;
                transform: scaleY(0);
                transform-origin: top;
            }
            .tab-btn.active::after {
                transform: scaleY(1);
            }
            h1 { font-size: 1.8rem; }
            .section-title { font-size: 1.5rem; }
        }
    </style>
</head>
<body>

    <div class="container">
        
        <!-- 1. Header -->
        <header>
            <div class="header-icon">
                <!-- Wallet/Money Icon -->
                <svg viewBox="0 0 24 24">
                    <path d="M21 7V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2v-2h-2v2H5V5h14v2h2zM22 9h-6c-1.1 0-2 .9-2 2v2c0 1.1.9 2 2 2h6c1.1 0 2-.9 2-2v-2c0-1.1-.9-2-2-2zm-2 3c-.55 0-1-.45-1-1s.45-1 1-1 1 .45 1 1-.45 1-1 1z"/>
                </svg>
            </div>
            <div class="badge-age">ช่วงวัยเป้าหมาย: 13 - 15 ปี (ม.1 - ม.3)</div>
            <h1>สมรรถนะทางการเงิน</h1>
            <div class="subtitle">Financial Competency for Junior High School Students</div>
        </header>

        <!-- 2. Financial Characteristics Card -->
        <section class="char-card">
            <h2>ลักษณะสำคัญของผู้เรียนในช่วงวัยนี้</h2>
            <p>"ช่วงวัยแห่งการสร้างวินัยและเตรียมความพร้อม เปลี่ยนผ่านจากการเรียนรู้ทางการเงินขั้นพื้นฐาน สู่การจัดสรรงบประมาณ การค้นหาอาชีพ และการทำความเข้าใจระบบเศรษฐกิจที่ซับซ้อนขึ้นในโลกยุคดิจิทัล"</p>
        </section>

        <!-- 3. K-S-A Interactive Tabs -->
        <section class="ksa-section">
            <div class="tabs-header">
                <button class="tab-btn active" onclick="openTab(event, 'knowledge')">
                    <svg viewBox="0 0 24 24"><path d="M12 3L1 9l4 2.18v6L12 21l7-3.82v-6l2-1.09V17h2V9L12 3zm6.82 6L12 12.72 5.18 9 12 5.28 18.82 9zM17 15.99l-5 2.73-5-2.73v-3.72L12 15l5-2.73v3.72z"/></svg>
                    Knowledge (ความรู้)
                </button>
                <button class="tab-btn" onclick="openTab(event, 'skills')">
                    <svg viewBox="0 0 24 24"><path d="M19.14,12.94c0.04-0.3,0.06-0.61,0.06-0.94c0-0.32-0.02-0.64-0.06-0.94l2.03-1.58c0.18-0.14,0.23-0.41,0.12-0.61 l-1.92-3.32c-0.12-0.22-0.37-0.29-0.59-0.22l-2.39,0.96c-0.5-0.38-1.03-0.7-1.62-0.94L14.4,2.81c-0.04-0.24-0.24-0.41-0.48-0.41 h-3.84c-0.24,0-0.43,0.17-0.47,0.41L9.25,5.35C8.66,5.59,8.12,5.92,7.63,6.29L5.24,5.33c-0.22-0.08-0.47,0-0.59,0.22L2.73,8.87 C2.62,9.08,2.66,9.34,2.86,9.48l2.03,1.58C4.84,11.36,4.8,11.69,4.8,12s0.02,0.64,0.06,0.94l-2.03,1.58 c-0.18,0.14-0.23,0.41-0.12,0.61l1.92,3.32c0.12,0.22,0.37,0.29,0.59,0.22l2.39-0.96c0.5,0.38,1.03,0.7,1.62,0.94l0.36,2.54 c0.05,0.24,0.24,0.41,0.48,0.41h3.84c0.24,0,0.43-0.17,0.47-0.41l0.36-2.54c0.59-0.24,1.13-0.56,1.62-0.94l2.39,0.96 c0.22,0.08,0.47,0,0.59-0.22l1.92-3.32c0.12-0.22,0.07-0.49-0.12-0.61L19.14,12.94z M12,15.6c-1.98,0-3.6-1.62-3.6-3.6 s1.62-3.6,3.6-3.6s3.6,1.62,3.6,3.6S13.98,15.6,12,15.6z"/></svg>
                    Skills (ทักษะ)
                </button>
                <button class="tab-btn" onclick="openTab(event, 'attitudes')">
                    <svg viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>
                    Attitudes (ทัศนคติ)
                </button>
            </div>

            <div id="knowledge" class="tab-content active">
                <ul class="ksa-list">
                    <li>เข้าใจกลไกของ "ดอกเบี้ยทบต้น" และปัจจัยที่ส่งผลต่อความสำเร็จในการออม</li>
                    <li>สามารถแยกแยะประเภทของหนี้ (หนี้ดี / หนี้พึงระวัง / หนี้อันตราย) และผลกระทบ</li>
                    <li>มีความเข้าใจระดับมหภาค เช่น เงินเฟ้อ เงินฝืด และอัตราแลกเปลี่ยนเงินตราที่มีผลต่อค่าเงิน</li>
                    <li>รู้จักการจัดการความเสี่ยง 4 มิติ (หลีกเลี่ยง, ลด, รับไว้, โอนย้าย)</li>
                </ul>
            </div>
            
            <div id="skills" class="tab-content">
                <ul class="ksa-list">
                    <li>สามารถ "จัดสรรงบประมาณ" (Budgeting) ผ่านการทำแผนใช้เงินอย่างเป็นระบบ</li>
                    <li>มีทักษะการตั้งเป้าหมายการเงินแบบ SMART ทั้งในระยะสั้นและระยะยาว</li>
                    <li>สามารถทำธุรกรรมพื้นฐานด้วยตนเอง เช่น การเปิดบัญชี และการใช้ Mobile Banking</li>
                    <li>รู้จักวิเคราะห์กลยุทธ์การตลาดและตัดสินใจซื้อสินค้าอย่างมีวิจารณญาณรอบคอบ</li>
                </ul>
            </div>

            <div id="attitudes" class="tab-content">
                <ul class="ksa-list">
                    <li>ตระหนักถึงการค้นหาความถนัดของตนเองเพื่อต่อยอดเป็นอาชีพในอนาคต</li>
                    <li>ให้ความสำคัญกับความปลอดภัยของข้อมูลส่วนบุคคลและ "รอยเท้าดิจิทัล" (Digital Footprint)</li>
                    <li>เข้าใจและตระหนักถึงบทบาทหน้าที่ของตนเองในฐานะผู้บริโภค ตลอดจนสิทธิในการคุ้มครอง</li>
                    <li>มีทัศนคติที่ดีต่อการเตรียมความพร้อมก่อนเข้าสู่การเป็นผู้มีรายได้ในอนาคต</li>
                </ul>
            </div>
        </section>

        <!-- 4. Sub-competency Section -->
        <h2 class="section-title">กรอบสมรรถนะย่อยที่สำคัญ</h2>
        <div class="accordion">
            <!-- Item 1 -->
            <div class="acc-item">
                <div class="acc-header" onclick="toggleAccordion(this)">
                    <span>1. การค้นหาตัวตนและการวางแผนอาชีพ</span>
                    <span class="icon">▼</span>
                </div>
                <div class="acc-content">
                    <div class="acc-body">
                        ผู้เรียนเริ่มเข้าสู่การค้นหาความถนัดและสิ่งที่สนใจ เพื่อนำไปสู่วางแผนอาชีพในอนาคต โดยต้องเข้าใจว่าแต่ละอาชีพมีคุณสมบัติที่ต้องการและให้ผลตอบแทนที่แตกต่างกัน ซึ่งปัจจัยเหล่านี้จะส่งผลกระทบโดยตรงต่อการดำเนินชีวิตและการจัดการการเงินส่วนบุคคลในระยะยาว
                    </div>
                </div>
            </div>

            <!-- Item 2 -->
            <div class="acc-item">
                <div class="acc-header" onclick="toggleAccordion(this)">
                    <span>2. การจัดสรรงบประมาณและการออม (Budgeting & Saving)</span>
                    <span class="icon">▼</span>
                </div>
                <div class="acc-content">
                    <div class="acc-body">
                        ยกระดับจากการออมเงินเบื้องต้น สู่การรู้จักจัดสรรทรัพยากรผ่านการทำ "แผนใช้เงิน" (Budgeting) รวมถึงการตั้งเป้าหมายทางการเงินที่ชัดเจนแบบ SMART ทั้งระยะสั้นและยาว และเริ่มทำความเข้าใจถึงความมหัศจรรย์ของ "ดอกเบี้ยทบต้น"
                    </div>
                </div>
            </div>

            <!-- Item 3 -->
            <div class="acc-item">
                <div class="acc-header" onclick="toggleAccordion(this)">
                    <span>3. ความเข้าใจเรื่องการบริหารหนี้สิน</span>
                    <span class="icon">▼</span>
                </div>
                <div class="acc-content">
                    <div class="acc-body">
                        สามารถแยกแยะได้ว่าหนี้ประเภทใดคือ "หนี้ดี" (สร้างรายได้/สินทรัพย์ในอนาคต), "หนี้พึงระวัง", และ "หนี้อันตราย" (หนี้นอกระบบ/บริโภคเกินตัว) พร้อมทั้งเข้าใจถึงผลกระทบและภาระผูกพันที่จะตามมาจากการเป็นหนี้
                    </div>
                </div>
            </div>

            <!-- Item 4 -->
            <div class="acc-item">
                <div class="acc-header" onclick="toggleAccordion(this)">
                    <span>4. เศรษฐกิจมหภาคและบริการทางการเงินยุคใหม่</span>
                    <span class="icon">▼</span>
                </div>
                <div class="acc-content">
                    <div class="acc-body">
                        เริ่มต้นทำความเข้าใจบริบทสังคมผ่านเรื่อง เงินเฟ้อ เงินฝืด และอัตราแลกเปลี่ยน รวมถึงเริ่มมีปฏิสัมพันธ์กับธนาคารมากขึ้น เช่น การเปิดบัญชี ทำธุรกรรมฝาก-ถอน และการใช้งาน Mobile Banking ควบคู่ไปกับการรู้เท่าทันกลยุทธ์การตลาด
                    </div>
                </div>
            </div>

            <!-- Item 5 -->
            <div class="acc-item">
                <div class="acc-header" onclick="toggleAccordion(this)">
                    <span>5. การจัดการความเสี่ยงและสิทธิในโลกดิจิทัล</span>
                    <span class="icon">▼</span>
                </div>
                <div class="acc-content">
                    <div class="acc-body">
                        เรียนรู้วิธีจัดการความเสี่ยงในชีวิต 4 รูปแบบ (หลีกเลี่ยง, ลด, รับไว้, โอนย้าย) และให้ความสำคัญขั้นสุดกับความปลอดภัยของข้อมูลส่วนบุคคล ระมัดระวังการสร้างรอยเท้าดิจิทัล (Digital Footprint) ที่อาจมีผลต่ออนาคต ตลอดจนเข้าใจสิทธิผู้บริโภคของตนเอง
                    </div>
                </div>
            </div>
        </div>

        <!-- 5. Activity Ideas Section -->
        <h2 class="section-title">ตัวอย่างกิจกรรมที่เหมาะสมกับวัย</h2>
        <div class="activities">
            <div class="activity-card">
                <div class="act-icon">
                    <svg viewBox="0 0 24 24"><path d="M12 3c-4.97 0-9 4.03-9 9s4.03 9 9 9 9-4.03 9-9c0-.46-.04-.92-.1-1.36-.98 1.37-2.58 2.26-4.4 2.26-2.98 0-5.4-2.42-5.4-5.4 0-1.81.89-3.41 2.26-4.39C12.92 3.04 12.46 3 12 3zm4.5 1.5c-2.48 0-4.5 2.02-4.5 4.5s2.02 4.5 4.5 4.5 4.5-2.02 4.5-4.5-2.02-4.5-4.5-4.5zM15 8h-1V6h-1v2h-1v1h1v2h1V9h1V8z"/></svg>
                </div>
                <h3>จำลองชีวิตอาชีพในฝัน</h3>
                <p>ค้นคว้าเงินเดือนจากอาชีพที่สนใจ แล้วนำมาฝึกจัดสรรงบประมาณ (Budgeting) หักค่าใช้จ่ายจำลอง เพื่อสะท้อนความเป็นจริงในอนาคต</p>
            </div>
            
            <div class="activity-card">
                <div class="act-icon">
                    <svg viewBox="0 0 24 24"><path d="M16 6l2.29 2.29-4.88 4.88-4-4L2 16.59 3.41 18l6-6 4 4 6.3-6.29L22 12V6z"/></svg>
                </div>
                <h3>นักสืบราคาสินค้า</h3>
                <p>เปรียบเทียบราคาอาหารหรือสินค้าในอดีตกับปัจจุบัน เพื่อทำความเข้าใจกลไกของ "เงินเฟ้อ" และอำนาจซื้อที่ลดลงอย่างเป็นรูปธรรม</p>
            </div>

            <div class="activity-card">
                <div class="act-icon">
                    <svg viewBox="0 0 24 24"><path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm0 10.99h7c-.53 4.12-3.28 7.79-7 8.94V12H5V6.3l7-3.11v8.8z"/></svg>
                </div>
                <h3>สแกนรอยเท้าดิจิทัล</h3>
                <p>ตรวจสอบข้อมูลสาธารณะของตนเองบนโลกโซเชียล เรียนรู้วิธีตั้งค่าความเป็นส่วนตัว และป้องกันภัยคุกคามทางการเงินผ่านออนไลน์</p>
            </div>
        </div>

        <!-- 6. Key Message Banner -->
        <div class="key-message">
            <h2>"สร้างวินัยตั้งแต่วันนี้ เพื่อรากฐานทางการเงินที่มั่นคงในอนาคต"</h2>
        </div>

    </div>

    <!-- JavaScript for Interactivity -->
    <script>
        // Tab switching logic
        function openTab(evt, tabName) {
            // Get all elements with class="tab-content" and hide them
            const tabcontent = document.getElementsByClassName("tab-content");
            for (let i = 0; i < tabcontent.length; i++) {
                tabcontent[i].style.display = "none";
                tabcontent[i].classList.remove("active");
            }

            // Get all elements with class="tab-btn" and remove the class "active"
            const tablinks = document.getElementsByClassName("tab-btn");
            for (let i = 0; i < tablinks.length; i++) {
                tablinks[i].classList.remove("active");
            }

            // Show the current tab, and add an "active" class to the button that opened the tab
            document.getElementById(tabName).style.display = "block";
            // A small delay to allow display:block to apply before adding opacity class for animation
            setTimeout(() => {
                document.getElementById(tabName).classList.add("active");
            }, 10);
            evt.currentTarget.classList.add("active");
        }

        // Accordion logic
        function toggleAccordion(element) {
            const item = element.parentElement;
            const content = item.querySelector('.acc-content');
            const isActive = item.classList.contains('active');

            // Close all items
            const allItems = document.querySelectorAll('.acc-item');
            allItems.forEach(i => {
                i.classList.remove('active');
                i.querySelector('.acc-content').style.maxHeight = null;
            });

            // Open clicked item if it wasn't already active
            if (!isActive) {
                item.classList.add('active');
                content.style.maxHeight = content.scrollHeight + "px";
            }
        }
    </script>
</body>
</html>
