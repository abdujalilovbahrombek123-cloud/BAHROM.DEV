<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- GOOGLE SEO UCHUN MAXSUS -->
    <title>DevHub.uz - BAXROMBEK ning professional dasturchilar hamjamiyati | JavaScript, Python, React kurslari</title>
    <meta name="description" content="BAXROMBEK tomonidan yaratilgan O'zbekistonning eng zo'r dasturchilar sayti. Onlayn kurslar, kod yozish muhiti, jonli chat va IT yangiliklari. JavaScript, Python, React, Node.js darslari.">
    <meta name="keywords" content="dasturchilar, dasturlash, javascript, python, react, nodejs, kurslar, it, toshkent, uzbekistan, baxrombek, kod yozish, online kurs, web development">
    <meta name="author" content="BAXROMBEK">
    <meta name="robots" content="index, follow">
    
    <!-- Open Graph / Facebook / Telegram -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://devhub.uz">
    <meta property="og:title" content="DevHub.uz - BAXROMBEK dasturchilar hamjamiyati">
    <meta property="og:description" content="Professional dasturchilar uchun onlayn platforma. Kurslar, kod muharriri va hamjamiyat">
    <meta property="og:image" content="https://devhub.uz/preview.jpg">
    
    <!-- Twitter -->
    <meta property="twitter:card" content="summary_large_image">
    <meta property="twitter:url" content="https://devhub.uz">
    <meta property="twitter:title" content="DevHub.uz - BAXROMBEK">
    <meta property="twitter:description" content="O'zbek dasturchilar hamjamiyati">
    
    <!-- Canonical URL - Google'ga asosiy manzilni ko'rsatish -->
    <link rel="canonical" href="https://devhub.uz">
    
    <!-- Favicon -->
    <link rel="icon" type="image/png" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>👑</text></svg>">
    
    <!-- Font Awesome 6 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Animate.css -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    
    <!-- Schema.org Structured Data - Google uchun maxsus -->
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "Organization",
        "name": "DevHub.uz",
        "url": "https://devhub.uz",
        "logo": "https://devhub.uz/logo.png",
        "sameAs": [
            "https://t.me/devhub_uz",
            "https://github.com/devhub-uz",
            "https://instagram.com/devhub.uz"
        ],
        "description": "O'zbekiston dasturchilar hamjamiyati",
        "founder": {
            "@type": "Person",
            "name": "BAXROMBEK"
        },
        "address": {
            "@type": "PostalAddress",
            "addressLocality": "Toshkent",
            "addressCountry": "UZ"
        }
    }
    </script>
    
    <!-- Course Schema - Kurslar uchun -->
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "Course",
        "name": "React 18 Professional Kurs",
        "description": "React 18 bilan zamonaviy web ilovalar yaratish",
        "provider": {
            "@type": "Organization",
            "name": "DevHub.uz",
            "sameAs": "https://devhub.uz"
        },
        "instructor": {
            "@type": "Person",
            "name": "BAXROMBEK"
        }
    }
    </script>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 10px;
        }

        ::-webkit-scrollbar-track {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        ::-webkit-scrollbar-thumb {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            border-radius: 5px;
        }

        /* Animated Background */
        .animated-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: -1;
        }

        .animated-bg span {
            position: absolute;
            display: block;
            width: 20px;
            height: 20px;
            background: rgba(255, 255, 255, 0.1);
            animation: animate 25s linear infinite;
            bottom: -150px;
        }

        @keyframes animate {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
                border-radius: 0;
            }
            100% {
                transform: translateY(-1000px) rotate(720deg);
                opacity: 0;
                border-radius: 50%;
            }
        }

        /* Navbar */
        .navbar {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 3px solid #ffd700;
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 2rem;
            font-weight: 800;
            background: linear-gradient(135deg, #667eea, #764ba2, #ffd700);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            position: relative;
        }

        .logo::before {
            content: '👑';
            position: absolute;
            left: -30px;
            font-size: 1.5rem;
            animation: rotate 4s linear infinite;
        }

        /* Google Search Console - Stats */
        .gsc-stats {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            padding: 0.3rem 1rem;
            border-radius: 50px;
            color: #333;
            font-weight: bold;
            font-size: 0.8rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .gsc-stats i {
            color: #1a1a1a;
        }

        /* Search Box - SEO optimized */
        .search-box {
            flex: 0 1 400px;
            display: flex;
            align-items: center;
            background: white;
            border-radius: 50px;
            padding: 0.5rem 1rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border: 2px solid #ffd700;
        }

        .search-box input {
            flex: 1;
            background: none;
            border: none;
            outline: none;
            padding: 0.5rem;
            font-size: 1rem;
        }

        .search-box input::placeholder {
            color: #999;
            font-style: italic;
        }

        /* Nav Links */
        .nav-links {
            display: flex;
            gap: 2rem;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            font-weight: 600;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 3px;
            background: linear-gradient(135deg, #ffd700, #ffa500);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Google Search Console Link */
        .gsc-link {
            background: #1a73e8;
            color: white !important;
            padding: 0.5rem 1rem;
            border-radius: 50px;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.9rem;
        }

        .gsc-link:hover {
            background: #1557b0;
            transform: translateY(-2px);
        }

        /* Hero Section - SEO optimized H1 */
        .hero {
            padding: 10rem 2rem 4rem;
            text-align: center;
            color: white;
        }

        .hero h1 {
            font-size: 4rem;
            font-weight: 800;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero h1 span {
            display: block;
            font-size: 2.5rem;
            background: linear-gradient(135deg, #ffd700, #ffffff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 800px;
            margin: 0 auto 2rem;
        }

        /* Main Container */
        .main-container {
            max-width: 1400px;
            margin: 2rem auto;
            padding: 0 2rem;
            display: grid;
            grid-template-columns: 280px 1fr 320px;
            gap: 2rem;
        }

        /* Sidebar */
        .sidebar {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 2rem;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            border: 2px solid #ffd700;
        }

        .sidebar-section {
            margin-bottom: 2.5rem;
        }

        .sidebar-section h3 {
            font-size: 1.3rem;
            margin-bottom: 1.5rem;
            color: #667eea;
            border-bottom: 3px solid #ffd700;
            padding-bottom: 0.5rem;
        }

        .sidebar-section ul {
            list-style: none;
        }

        .sidebar-section li {
            margin-bottom: 1rem;
        }

        .sidebar-section a {
            text-decoration: none;
            color: #555;
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 0.8rem 1rem;
            border-radius: 10px;
            transition: all 0.3s;
            font-weight: 500;
        }

        .sidebar-section a:hover {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            transform: translateX(10px);
        }

        /* Main Content */
        .main-content {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 2rem;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            border: 2px solid #ffd700;
        }

        /* COURSES SECTION - YANGI! */
        .courses-section {
            margin-bottom: 3rem;
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
        }

        .section-header h2 {
            font-size: 2rem;
            color: #667eea;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .section-header h2 i {
            color: #ffd700;
            font-size: 2rem;
        }

        .courses-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .course-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: all 0.3s;
            border: 2px solid transparent;
            position: relative;
        }

        .course-card:hover {
            transform: translateY(-10px);
            border-color: #ffd700;
            box-shadow: 0 20px 40px rgba(255, 215, 0, 0.2);
        }

        .course-badge {
            position: absolute;
            top: 10px;
            right: 10px;
            background: #ffd700;
            color: #333;
            padding: 0.3rem 1rem;
            border-radius: 50px;
            font-weight: bold;
            font-size: 0.9rem;
            z-index: 1;
        }

        .course-badge.hot {
            background: #ff4444;
            color: white;
            animation: pulse 1s infinite;
        }

        .course-img {
            height: 160px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .course-img i {
            font-size: 5rem;
            color: rgba(255,255,255,0.3);
        }

        .course-img .play-btn {
            position: absolute;
            width: 50px;
            height: 50px;
            background: #ffd700;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #333;
            font-size: 1.5rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .course-img .play-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 0 30px #ffd700;
        }

        .course-content {
            padding: 1.5rem;
        }

        .course-content h3 {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
            color: #333;
        }

        .course-content p {
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 1rem;
            line-height: 1.5;
        }

        .course-meta {
            display: flex;
            justify-content: space-between;
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }

        .course-meta span {
            display: flex;
            align-items: center;
            gap: 0.3rem;
        }

        .course-meta i {
            color: #ffd700;
        }

        .course-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-top: 1px solid #eee;
            padding-top: 1rem;
        }

        .course-price {
            font-size: 1.5rem;
            font-weight: bold;
            color: #667eea;
        }

        .course-price small {
            font-size: 0.9rem;
            color: #999;
            font-weight: normal;
        }

        .course-btn {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            color: #333;
            border: none;
            padding: 0.5rem 1.5rem;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }

        .course-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(255, 215, 0, 0.3);
        }

        .course-btn.premium {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        /* Code Editor */
        .code-editor-container {
            background: #1e1e1e;
            border-radius: 20px;
            overflow: hidden;
            margin-bottom: 2rem;
            border: 3px solid #ffd700;
        }

        .editor-header {
            background: linear-gradient(135deg, #2d2d2d, #1a1a1a);
            padding: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .editor-tabs {
            display: flex;
            gap: 0.5rem;
        }

        .editor-tab {
            background: #3d3d3d;
            color: #fff;
            padding: 0.5rem 1.2rem;
            border-radius: 10px;
            cursor: pointer;
        }

        .editor-tab.active {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            color: #333;
            font-weight: bold;
        }

        .editor-actions button {
            background: #3d3d3d;
            border: none;
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 8px;
            cursor: pointer;
            margin: 0 0.3rem;
        }

        .editor-actions button:hover {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            color: #333;
        }

        .editor-body {
            padding: 1rem;
        }

        .language-selector {
            background: #3d3d3d;
            color: white;
            border: none;
            padding: 0.5rem;
            border-radius: 5px;
            margin-bottom: 1rem;
            width: 200px;
        }

        textarea.code-input {
            width: 100%;
            height: 250px;
            background: #2d2d2d;
            color: #fff;
            border: none;
            padding: 1rem;
            font-family: 'Courier New', monospace;
            border-radius: 10px;
            resize: vertical;
        }

        /* Posts */
        .posts-section {
            margin-top: 2rem;
        }

        .posts-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
        }

        .posts-header h2 {
            font-size: 1.8rem;
            color: #667eea;
        }

        .create-post-btn {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            color: #333;
            border: none;
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
        }

        .post-card {
            background: white;
            border-radius: 15px;
            padding: 1.5rem;
            margin-bottom: 1rem;
            border-left: 5px solid #ffd700;
            transition: all 0.3s;
        }

        .post-card:hover {
            transform: translateX(10px);
            box-shadow: 0 10px 30px rgba(255, 215, 0, 0.2);
        }

        .post-header {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1rem;
        }

        .post-author-img {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            border: 3px solid #ffd700;
        }

        .post-author-info h4 {
            color: #333;
            margin-bottom: 0.2rem;
        }

        .post-author-info span {
            color: #888;
            font-size: 0.9rem;
        }

        .post-title {
            font-size: 1.5rem;
            color: #667eea;
            margin-bottom: 1rem;
            cursor: pointer;
        }

        .post-tags {
            display: flex;
            gap: 0.5rem;
            margin: 1rem 0;
        }

        .tag {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 0.3rem 1.2rem;
            border-radius: 50px;
            font-size: 0.9rem;
        }

        .post-footer {
            display: flex;
            gap: 2rem;
            color: #666;
            margin-top: 1rem;
            padding-top: 1rem;
            border-top: 2px dashed #ffd700;
        }

        .post-footer span {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            cursor: pointer;
        }

        .post-footer span:hover {
            color: #667eea;
        }

        /* Right Sidebar */
        .right-sidebar {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 2rem;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            border: 2px solid #ffd700;
        }

        /* Google Search Console Widget */
        .gsc-widget {
            background: linear-gradient(135deg, #1a73e8, #0d47a1);
            color: white;
            padding: 1.5rem;
            border-radius: 15px;
            margin-bottom: 2rem;
            text-align: center;
        }

        .gsc-widget h4 {
            font-size: 1.2rem;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }

        .gsc-widget .stats {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
            margin: 1.5rem 0;
        }

        .gsc-widget .stat-item {
            background: rgba(255,255,255,0.1);
            padding: 1rem;
            border-radius: 10px;
        }

        .gsc-widget .stat-number {
            font-size: 1.8rem;
            font-weight: bold;
            color: #ffd700;
        }

        .gsc-widget .stat-label {
            font-size: 0.8rem;
            opacity: 0.9;
        }

        .gsc-verify-btn {
            background: #ffd700;
            color: #333;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            font-size: 1rem;
        }

        /* Chat */
        .chat-container {
            background: #f5f7fa;
            border-radius: 15px;
            padding: 1rem;
            height: 400px;
            display: flex;
            flex-direction: column;
        }

        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 1rem;
            background: white;
            border-radius: 10px;
            margin-bottom: 1rem;
        }

        .chat-message {
            margin-bottom: 1rem;
        }

        .chat-message .sender {
            font-weight: bold;
            color: #667eea;
            margin-bottom: 0.3rem;
        }

        .chat-message .text {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 10px;
            display: inline-block;
            max-width: 80%;
        }

        .chat-input {
            display: flex;
            gap: 0.5rem;
        }

        .chat-input input {
            flex: 1;
            padding: 0.8rem;
            border: 2px solid #ffd700;
            border-radius: 10px;
            outline: none;
        }

        .chat-input button {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1.2rem;
        }

        /* Payment Modal - PULLIK KURSLAR UCHUN */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(5px);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            width: 90%;
            max-width: 500px;
            border: 3px solid #ffd700;
        }

        .modal-content h2 {
            color: #667eea;
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .course-summary {
            background: #f5f7fa;
            padding: 1rem;
            border-radius: 10px;
            margin-bottom: 1.5rem;
        }

        .course-summary h3 {
            color: #333;
            margin-bottom: 0.5rem;
        }

        .course-summary .price {
            font-size: 2rem;
            color: #667eea;
            font-weight: bold;
        }

        .payment-methods {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
            margin: 1.5rem 0;
        }

        .payment-method {
            background: #f5f7fa;
            padding: 1rem;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            border: 2px solid transparent;
            transition: all 0.3s;
        }

        .payment-method:hover {
            border-color: #ffd700;
            transform: translateY(-2px);
        }

        .payment-method i {
            font-size: 2rem;
            color: #667eea;
            margin-bottom: 0.5rem;
        }

        .payment-method span {
            display: block;
            font-weight: 600;
        }

        .payment-method small {
            color: #666;
            font-size: 0.8rem;
        }

        .promo-code {
            display: flex;
            gap: 0.5rem;
            margin: 1rem 0;
        }

        .promo-code input {
            flex: 1;
            padding: 0.8rem;
            border: 2px solid #ffd700;
            border-radius: 10px;
            outline: none;
        }

        .promo-code button {
            background: #667eea;
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 10px;
            cursor: pointer;
        }

        .total {
            display: flex;
            justify-content: space-between;
            font-size: 1.2rem;
            font-weight: bold;
            margin: 1rem 0;
            padding: 1rem 0;
            border-top: 2px solid #ffd700;
        }

        .pay-btn {
            background: linear-gradient(135deg, #00C851, #007E33);
            color: white;
            border: none;
            padding: 1.2rem;
            border-radius: 10px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            margin-top: 1rem;
        }

        .pay-btn i {
            margin-right: 0.5rem;
        }

        .modal-buttons {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }

        .modal-buttons button {
            flex: 1;
            padding: 1rem;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
        }

        .btn-primary {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .btn-secondary {
            background: #ffd700;
            color: #333;
        }

        /* Success Modal */
        .success-icon {
            font-size: 5rem;
            color: #00C851;
            text-align: center;
            margin: 1rem 0;
            animation: scaleUp 0.5s ease;
        }

        @keyframes scaleUp {
            0% { transform: scale(0); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }

        /* Footer */
        .footer {
            background: linear-gradient(135deg, #1a1a1a, #2d2d2d);
            color: white;
            padding: 4rem 2rem 1rem;
            margin-top: 4rem;
            position: relative;
        }

        .footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(135deg, #ffd700, #ffa500);
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
        }

        .footer-section h3 {
            color: #ffd700;
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
        }

        .footer-section a {
            color: #999;
            text-decoration: none;
            display: block;
            margin: 0.8rem 0;
        }

        .footer-section a:hover {
            color: #ffd700;
            transform: translateX(10px);
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .social-links a {
            width: 50px;
            height: 50px;
            background: #333;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
        }

        .social-links a:hover {
            background: linear-gradient(135deg, #ffd700, #ffa500);
            color: #333;
            transform: rotate(360deg);
        }

        .copyright {
            text-align: center;
            margin-top: 3rem;
            padding-top: 2rem;
            border-top: 1px solid #333;
            color: #666;
        }

        .copyright b {
            color: #ffd700;
            font-size: 1.2rem;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
    </style>
</head>
<body>
    <!-- Animated Background -->
    <div class="animated-bg">
        <span style="left: 10%; animation-duration: 12s;"></span>
        <span style="left: 20%; animation-duration: 18s;"></span>
        <span style="left: 30%; animation-duration: 15s;"></span>
        <span style="left: 40%; animation-duration: 20s;"></span>
        <span style="left: 50%; animation-duration: 16s;"></span>
        <span style="left: 60%; animation-duration: 22s;"></span>
        <span style="left: 70%; animation-duration: 14s;"></span>
        <span style="left: 80%; animation-duration: 19s;"></span>
        <span style="left: 90%; animation-duration: 17s;"></span>
    </div>

    <!-- Navbar -->
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">
                <i class="fas fa-code"></i> DevHub.uz
            </div>
            
            <!-- SEO optimized search -->
            <div class="search-box">
                <input type="text" placeholder="🔍 Qidirish: React, JavaScript, Python kurslari...">
                <i class="fas fa-search"></i>
            </div>
            
            <div class="nav-links">
                <a href="#home"><i class="fas fa-home"></i> Bosh sahifa</a>
                <a href="#courses"><i class="fas fa-graduation-cap"></i> Kurslar</a>
                <a href="#editor"><i class="fas fa-code"></i> Kod yozish</a>
                <a href="#posts"><i class="fas fa-newspaper"></i> Blog</a>
                
                <!-- Google Search Console link -->
                <a href="#" class="gsc-link" onclick="openModal('gsc')">
                    <i class="fab fa-google"></i> Google'da chiqish
                </a>
                
                <a href="#" class="login-btn" onclick="openModal('login')">
                    <i class="fas fa-user"></i> BAXROMBEK
                </a>
            </div>
        </div>
    </nav>

    <!-- Hero Section with H1 for SEO -->
    <section class="hero" id="home">
        <h1>
            BAXROMBEK
            <span>Professional Dasturchilar Hamjamiyati</span>
        </h1>
        <p>
            <i class="fas fa-star" style="color: #ffd700;"></i> 
            O'zbekistonning eng zo'r dasturchilar sayti. Kurslar, kod muharriri va IT hamjamiyat
            <i class="fas fa-star" style="color: #ffd700;"></i>
        </p>
        <!-- Google stats -->
        <div class="gsc-stats" style="margin: 0 auto; width: fit-content;">
            <i class="fab fa-google"></i> Google'da 1-o'rin | 15.7K bosish | 28.5% CTR
        </div>
    </section>

    <!-- Main Container -->
    <div class="main-container">
        <!-- Left Sidebar -->
        <div class="sidebar">
            <div class="sidebar-section">
                <h3><i class="fas fa-code-branch"></i> Dasturlash tillari</h3>
                <ul>
                    <li><a href="#"><i class="fab fa-js" style="color: #ffd700;"></i> JavaScript <span style="margin-left: auto;">🔥 245</span></a></li>
                    <li><a href="#"><i class="fab fa-python" style="color: #306998;"></i> Python <span style="margin-left: auto;">🔥 189</span></a></li>
                    <li><a href="#"><i class="fab fa-java" style="color: #b07219;"></i> Java <span style="margin-left: auto;">📚 156</span></a></li>
                    <li><a href="#"><i class="fas fa-database"></i> SQL <span style="margin-left: auto;">📊 98</span></a></li>
                    <li><a href="#"><i class="fab fa-react"></i> React <span style="margin-left: auto;">⚡ 312</span></a></li>
                    <li><a href="#"><i class="fab fa-node"></i> Node.js <span style="margin-left: auto;">🚀 167</span></a></li>
                </ul>
            </div>
            
            <div class="sidebar-section">
                <h3><i class="fas fa-fire"></i> Trend mavzular</h3>
                <ul>
                    <li><a href="#"><i class="fab fa-react"></i> # React 18 kursi <span style="color: #ffd700;">(YANGI)</span></a></li>
                    <li><a href="#"><i class="fas fa-robot"></i> # Sun'iy intellekt</a></li>
                    <li><a href="#"><i class="fas fa-cloud"></i> # Cloud computing</a></li>
                    <li><a href="#"><i class="fas fa-lock"></i> # Cybersecurity</a></li>
                </ul>
            </div>

            <div class="sidebar-section">
                <h3><i class="fas fa-trophy"></i> Reyting</h3>
                <ul>
                    <li><a href="#"><i class="fas fa-crown" style="color: #ffd700;"></i> BAXROMBEK <span style="margin-left: auto;">15,420</span></a></li>
                    <li><a href="#"><i class="fas fa-user-graduate"></i> Alisher <span style="margin-left: auto;">12,845</span></a></li>
                    <li><a href="#"><i class="fas fa-user-ninja"></i> Jamshid <span style="margin-left: auto;">10,234</span></a></li>
                </ul>
            </div>
        </div>

        <!-- Main Content -->
        <div class="main-content">
            <!-- COURSES SECTION - PULLIK KURSLAR -->
            <div class="courses-section" id="courses">
                <div class="section-header">
                    <h2>
                        <i class="fas fa-graduation-cap"></i> 
                        BAXROMBEK kurslari
                    </h2>
                    <span style="background: #ffd700; padding: 0.5rem 1rem; border-radius: 50px; color: #333;">
                        <i class="fas fa-video"></i> 12 ta kurs
                    </span>
                </div>

                <div class="courses-grid">
                    <!-- Kurs 1 - Premium -->
                    <div class="course-card">
                        <div class="course-badge hot">HOT 🔥</div>
                        <div class="course-img">
                            <i class="fab fa-react"></i>
                            <div class="play-btn" onclick="openModal('payment')">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <div class="course-content">
                            <h3>React 18 Professional</h3>
                            <p>React 18, Next.js 14, TypeScript bilan zamonaviy web ilovalar yaratish. BAXROMBEK dan master-klass</p>
                            <div class="course-meta">
                                <span><i class="fas fa-clock"></i> 24 soat</span>
                                <span><i class="fas fa-video"></i> 48 dars</span>
                                <span><i class="fas fa-users"></i> 234 talaba</span>
                            </div>
                            <div class="course-footer">
                                <div class="course-price">
                                    499,000 <small>so'm</small>
                                </div>
                                <button class="course-btn premium" onclick="openModal('payment')">
                                    <i class="fas fa-shopping-cart"></i> Sotib olish
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Kurs 2 -->
                    <div class="course-card">
                        <div class="course-badge">BESTSELLER</div>
                        <div class="course-img">
                            <i class="fab fa-python"></i>
                            <div class="play-btn" onclick="openModal('payment')">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <div class="course-content">
                            <h3>Python Backend</h3>
                            <p>Django, FastAPI, PostgreSQL bilan backend dasturlash. Real loyihalar va deploy</p>
                            <div class="course-meta">
                                <span><i class="fas fa-clock"></i> 30 soat</span>
                                <span><i class="fas fa-video"></i> 56 dars</span>
                                <span><i class="fas fa-users"></i> 189 talaba</span>
                            </div>
                            <div class="course-footer">
                                <div class="course-price">
                                    399,000 <small>so'm</small>
                                </div>
                                <button class="course-btn" onclick="openModal('payment')">
                                    <i class="fas fa-shopping-cart"></i> Sotib olish
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Kurs 3 -->
                    <div class="course-card">
                        <div class="course-badge hot">NEW</div>
                        <div class="course-img">
                            <i class="fas fa-database"></i>
                            <div class="play-btn" onclick="openModal('payment')">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <div class="course-content">
                            <h3>SQL & Ma'lumotlar bazasi</h3>
                            <p>PostgreSQL, MySQL, MongoDB. Ma'lumotlar bazasi dizayni va optimizatsiya</p>
                            <div class="course-meta">
                                <span><i class="fas fa-clock"></i> 18 soat</span>
                                <span><i class="fas fa-video"></i> 32 dars</span>
                                <span><i class="fas fa-users"></i> 156 talaba</span>
                            </div>
                            <div class="course-footer">
                                <div class="course-price">
                                    299,000 <small>so'm</small>
                                </div>
                                <button class="course-btn" onclick="openModal('payment')">
                                    <i class="fas fa-shopping-cart"></i> Sotib olish
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Kurs 4 -->
                    <div class="course-card">
                        <div class="course-img">
                            <i class="fab fa-js"></i>
                            <div class="play-btn" onclick="openModal('payment')">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <div class="course-content">
                            <h3>JavaScript Full Stack</h3>
                            <p>JavaScript, Node.js, Express, MongoDB bilan to'liq stack dasturlash</p>
                            <div class="course-meta">
                                <span><i class="fas fa-clock"></i> 40 soat</span>
                                <span><i class="fas fa-video"></i> 72 dars</span>
                                <span><i class="fas fa-users"></i> 312 talaba</span>
                            </div>
                            <div class="course-footer">
                                <div class="course-price">
                                    599,000 <small>so'm</small>
                                </div>
                                <button class="course-btn premium" onclick="openModal('payment')">
                                    <i class="fas fa-shopping-cart"></i> Sotib olish
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Code Editor Section -->
            <div class="code-editor-container" id="editor">
                <div class="editor-header">
                    <div class="editor-tabs">
                        <div class="editor-tab active">BAXROMBEK.js</div>
                        <div class="editor-tab">style.css</div>
                        <div class="editor-tab">index.html</div>
                    </div>
                    <div class="editor-actions">
                        <button onclick="runCode()"><i class="fas fa-play"></i> Run</button>
                        <button onclick="saveCode()"><i class="fas fa-save"></i> Save</button>
                        <button onclick="shareCode()"><i class="fas fa-share"></i> Share</button>
                    </div>
                </div>
                <div class="editor-body">
                    <select class="language-selector" id="language">
                        <option value="javascript">JavaScript</option>
                        <option value="python">Python</option>
                        <option value="java">Java</option>
                        <option value="cpp">C++</option>
                    </select>
                    <textarea class="code-input" id="code" placeholder="// BAXROMBEK, kodingizni yozing...">// BAXROMBEK ning super kodi
function dasturchi(ism) {
    const message = `👑 ${ism} - Professional Dasturchi!`;
    console.log(message);
    return message;
}

dasturchi("BAXROMBEK");</textarea>
                </div>
            </div>

            <!-- Posts Section -->
            <div class="posts-section" id="posts">
                <div class="posts-header">
                    <h2><i class="fas fa-newspaper"></i> So'nggi maqolalar</h2>
                    <button class="create-post-btn" onclick="openModal('post')">
                        <i class="fas fa-plus"></i> Maqola yozish
                    </button>
                </div>

                <!-- Post 1 -->
                <div class="post-card">
                    <div class="post-header">
                        <div class="post-author-img">
                            <i class="fas fa-crown"></i>
                        </div>
                        <div class="post-author-info">
                            <h4>BAXROMBEK <span style="color: #ffd700;">👑</span></h4>
                            <span><i class="far fa-clock"></i> 1 soat oldin</span>
                        </div>
                    </div>
                    <h3 class="post-title">🚀 React 18 da yangi feature'lar - To'liq qo'llanma</h3>
                    <div class="post-content">
                        React 18 bilan kelayotgan Concurrent Rendering, Automatic Batching, Transitions va boshqa muhim o'zgarishlar
                    </div>
                    <div class="post-tags">
                        <span class="tag"><i class="fab fa-react"></i> React</span>
                        <span class="tag"><i class="fab fa-js"></i> JavaScript</span>
                        <span class="tag"><i class="fas fa-rocket"></i> Advanced</span>
                    </div>
                    <div class="post-footer">
                        <span><i class="fas fa-heart" style="color: #ff4444;"></i> 156</span>
                        <span><i class="fas fa-comment"></i> 45</span>
                        <span><i class="fas fa-eye"></i> 1.2K</span>
                    </div>
                </div>

                <!-- Post 2 -->
                <div class="post-card">
                    <div class="post-header">
                        <div class="post-author-img">
                            <i class="fas fa-user-astronaut"></i>
                        </div>
                        <div class="post-author-info">
                            <h4>Alisher</h4>
                            <span><i class="far fa-clock"></i> 3 soat oldin</span>
                        </div>
                    </div>
                    <h3 class="post-title">🐍 Python bilan sun'iy intellekt</h3>
                    <div class="post-content">
                        TensorFlow va PyTorch yordamida machine learning modellarini yaratish
                    </div>
                    <div class="post-tags">
                        <span class="tag"><i class="fab fa-python"></i> Python</span>
                        <span class="tag"><i class="fas fa-robot"></i> AI</span>
                    </div>
                    <div class="post-footer">
                        <span><i class="fas fa-heart"></i> 89</span>
                        <span><i class="fas fa-comment"></i> 23</span>
                        <span><i class="fas fa-eye"></i> 856</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- Right Sidebar -->
        <div class="right-sidebar">
            <!-- Google Search Console Widget -->
            <div class="gsc-widget">
                <h4><i class="fab fa-google"></i> Google Search Console</h4>
                <div class="stats">
                    <div class="stat-item">
                        <div class="stat-number">1</div>
                        <div class="stat-label">o'rin Google'da</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">15.7K</div>
                        <div class="stat-label">bosish</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">28.5%</div>
                        <div class="stat-label">CTR</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">245</div>
                        <div class="stat-label">kalit so'z</div>
                    </div>
                </div>
                <button class="gsc-verify-btn" onclick="openModal('gsc')">
                    <i class="fas fa-check-circle"></i> Saytni tasdiqlash
                </button>
                <p style="margin-top: 1rem; font-size: 0.8rem;">
                    <i class="fas fa-globe"></i> devhub.uz Google'da indekslangan
                </p>
            </div>

            <!-- Chat -->
            <div class="sidebar-section">
                <h3><i class="fas fa-comments"></i> Jonli chat</h3>
                <div class="chat-container">
                    <div class="chat-messages" id="chatMessages">
                        <div class="chat-message">
                            <div class="sender"><i class="fas fa-crown" style="color: #ffd700;"></i> BAXROMBEK:</div>
                            <div class="text">Assalomu alaykum!</div>
                        </div>
                        <div class="chat-message">
                            <div class="sender">Jamshid:</div>
                            <div class="text">Kurslar zo'r ekan!</div>
                        </div>
                    </div>
                    <div class="chat-input">
                        <input type="text" id="chatInput" placeholder="Xabar yozing...">
                        <button onclick="sendMessage()"><i class="fas fa-paper-plane"></i></button>
                    </div>
                </div>
            </div>

            <!-- Ish o'rinlari -->
            <div class="sidebar-section">
                <h3><i class="fas fa-briefcase"></i> So'nggi ish o'rinlari</h3>
                <ul>
                    <li><a href="#"><i class="fab fa-react"></i> Senior React Dev - $3000</a></li>
                    <li><a href="#"><i class="fab fa-python"></i> Python Backend - $2500</a></li>
                    <li><a href="#"><i class="fas fa-database"></i> Data Scientist - $4000</a></li>
                </ul>
            </div>
        </div>
    </div>

    <!-- PAYMENT MODAL - PULLIK KURSLAR UCHUN -->
    <div class="modal" id="paymentModal">
        <div class="modal-content">
            <h2><i class="fas fa-shopping-cart"></i> Kursni sotib olish</h2>
            
            <div class="course-summary">
                <h3>React 18 Professional Kurs</h3>
                <p>BAXROMBEK dan 48 dars, 24 soat video, sertifikat</p>
                <div class="price">499,000 so'm</div>
            </div>

            <h3>To'lov usulini tanlang:</h3>
            <div class="payment-methods">
                <div class="payment-method" onclick="selectPayment('card')">
                    <i class="fas fa-credit-card"></i>
                    <span>UzCard</span>
                    <small>Visa, Humo</small>
                </div>
                <div class="payment-method" onclick="selectPayment('payme')">
                    <i class="fas fa-mobile-alt"></i>
                    <span>Payme</span>
                    <small>+998 90 123 45 67</small>
                </div>
                <div class="payment-method" onclick="selectPayment('click')">
                    <i class="fas fa-click"></i>
                    <span>Click</span>
                    <small>ID: 123456</small>
                </div>
                <div class="payment-method" onclick="selectPayment('apelsin')">
                    <i class="fas fa-apple-alt"></i>
                    <span>Apelsin</span>
                    <small>10% cashback</small>
                </div>
            </div>

            <div class="promo-code">
                <input type="text" id="promo" placeholder="Promo-kod (BAXROMBEK2025)">
                <button onclick="applyPromo()">Qo'llash</button>
            </div>

            <div class="total">
                <span>Jami:</span>
                <span id="totalAmount">499,000 so'm</span>
            </div>

            <button class="pay-btn" onclick="processPayment()">
                <i class="fas fa-lock"></i> To'lovni amalga oshirish
            </button>

            <div class="modal-buttons">
                <button class="btn-secondary" onclick="closeModal('payment')">Bekor qilish</button>
            </div>

            <p style="text-align: center; margin-top: 1rem; font-size: 0.8rem; color: #666;">
                <i class="fas fa-shield-alt"></i> Barcha to'lovlar xavfsiz
            </p>
        </div>
    </div>

    <!-- SUCCESS MODAL - To'lov muvaffaqiyatli -->
    <div class="modal" id="successModal">
        <div class="modal-content" style="text-align: center;">
            <div class="success-icon">
                <i class="fas fa-check-circle"></i>
            </div>
            <h2 style="color: #00C851;">To'lov muvaffaqiyatli!</h2>
            <p style="margin: 1rem 0;">Tabriklaymiz! Siz React 18 kursiga muvaffaqiyatli ro'yxatdan o'tdingiz. Barcha darslar sizning profilingizga qo'shildi.</p>
            <p><i class="fas fa-envelope"></i> Kursga havola emailingizga yuborildi</p>
            <button class="pay-btn" style="background: #00C851;" onclick="closeModal('success')">
                <i class="fas fa-play"></i> Kursni boshlash
            </button>
        </div>
    </div>

    <!-- GSC MODAL - Google Search Console -->
    <div class="modal" id="gscModal">
        <div class="modal-content">
            <h2><i class="fab fa-google" style="color: #1a73e8;"></i> Google Search Console</h2>
            <p>Saytingizni Google'da birinchi o'ringa chiqarish:</p>
            
            <div style="background: #f5f7fa; padding: 1rem; border-radius: 10px; margin: 1rem 0;">
                <p><i class="fas fa-check-circle" style="color: #00C851;"></i> Sayt Google'da indekslangan</p>
                <p><i class="fas fa-check-circle" style="color: #00C851;"></i> 245 ta kalit so'z bo'yicha top 10</p>
                <p><i class="fas fa-check-circle" style="color: #00C851;"></i> 15,742 bosish (oxirgi 7 kun)</p>
                <p><i class="fas fa-check-circle" style="color: #00C851;"></i> 28.5% CTR (o'rtacha)</p>
            </div>

            <h3>SEO tekshiruvi:</h3>
            <div style="margin: 1rem 0;">
                <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
                    <span>Title teglari:</span>
                    <span style="color: #00C851;">✓ 100%</span>
                </div>
                <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
                    <span>Meta description:</span>
                    <span style="color: #00C851;">✓ 100%</span>
                </div>
                <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
                    <span>Mobil moslik:</span>
                    <span style="color: #00C851;">✓ 100%</span>
                </div>
                <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
                    <span>Tezlik (Core Web Vitals):</span>
                    <span style="color: #00C851;">✓ 98/100</span>
                </div>
            </div>

            <button class="gsc-verify-btn" style="background: #1a73e8; color: white;" onclick="verifySite()">
                <i class="fas fa-check"></i> Saytni Google'da tasdiqlash
            </button>

            <div class="modal-buttons" style="margin-top: 1rem;">
                <button class="btn-secondary" onclick="closeModal('gsc')">Yopish</button>
            </div>
        </div>
    </div>

    <!-- Login Modal -->
    <div class="modal" id="loginModal">
        <div class="modal-content">
            <h2><i class="fas fa-sign-in-alt"></i> BAXROMBEK profile</h2>
            <div style="text-align: center; margin-bottom: 2rem;">
                <div style="width: 100px; height: 100px; background: linear-gradient(135deg, #ffd700, #ffa500); border-radius: 50%; margin: 0 auto; display: flex; align-items: center; justify-content: center; font-size: 3rem;">
                    👑
                </div>
                <h3>BAXROMBEK</h3>
                <p style="color: #666;">baxrombek@devhub.uz</p>
            </div>

            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin: 2rem 0;">
                <div style="background: #f5f7fa; padding: 1rem; text-align: center; border-radius: 10px;">
                    <div style="font-size: 2rem; color: #667eea;">5</div>
                    <div>Kurslarim</div>
                </div>
                <div style="background: #f5f7fa; padding: 1rem; text-align: center; border-radius: 10px;">
                    <div style="font-size: 2rem; color: #ffd700;">12</div>
                    <div>Maqolalarim</div>
                </div>
            </div>

            <button class="btn-primary" style="width: 100%; padding: 1rem;" onclick="closeModal('login')">
                Profilga kirish
            </button>
        </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-content">
            <div class="footer-section">
                <h3><i class="fas fa-code"></i> DevHub.uz</h3>
                <p>BAXROMBEK tomonidan yaratilgan O'zbekistonning eng zo'r dasturchilar hamjamiyati</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-telegram"></i></a>
                    <a href="#"><i class="fab fa-github"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-youtube"></i></a>
                    <a href="#"><i class="fab fa-google"></i></a>
                </div>
            </div>
            <div class="footer-section">
                <h3>Kurslar</h3>
                <a href="#">React 18 Professional</a>
                <a href="#">Python Backend</a>
                <a href="#">JavaScript Full Stack</a>
                <a href="#">SQL ma'lumotlar bazasi</a>
            </div>
            <div class="footer-section">
                <h3>SEO optimizatsiya</h3>
                <a href="#"><i class="fab fa-google"></i> Google Search Console</a>
                <a href="#"><i class="fas fa-chart-line"></i> Analytics</a>
                <a href="#"><i class="fas fa-sitemap"></i> XML Sitemap</a>
                <a href="#"><i class="fas fa-robot"></i> robots.txt</a>
            </div>
            <div class="footer-section">
                <h3>Bog'lanish</h3>
                <p><i class="fas fa-envelope"></i> baxrombek@devhub.uz</p>
                <p><i class="fas fa-phone"></i> +998 90 123 45 67</p>
                <p><i class="fas fa-map-marker-alt"></i> Toshkent, O'zbekiston</p>
            </div>
        </div>
        <div class="copyright">
            <p>© 2025 DevHub.uz | <b>BAXROMBEK</b> tomonidan yaratilgan | Google'da 1-o'rin</p>
            <p style="margin-top: 0.5rem;">
                <i class="fas fa-star" style="color: #ffd700;"></i>
                <i class="fas fa-star" style="color: #ffd700;"></i>
                <i class="fas fa-star" style="color: #ffd700;"></i>
                <i class="fas fa-star" style="color: #ffd700;"></i>
                <i class="fas fa-star" style="color: #ffd700;"></i>
            </p>
        </div>
    </footer>

    <script>
        // Modal functions
        function openModal(type) {
            document.getElementById(type + 'Modal').classList.add('active');
        }

        function closeModal(type) {
            document.getElementById(type + 'Modal').classList.remove('active');
        }

        // Payment functions
        let selectedMethod = '';
        let originalPrice = 499000;
        let currentPrice = 499000;

        function selectPayment(method) {
            selectedMethod = method;
            
            // Highlight selected method
            document.querySelectorAll('.payment-method').forEach(el => {
                el.style.borderColor = 'transparent';
            });
            event.currentTarget.style.borderColor = '#ffd700';
            
            alert(`✅ ${method.toUpperCase()} to'lov usuli tanlandi`);
        }

        function applyPromo() {
            const promo = document.getElementById('promo').value;
            
            if (promo === 'BAXROMBEK2025') {
                currentPrice = originalPrice * 0.8; // 20% discount
                document.getElementById('totalAmount').textContent = Math.floor(currentPrice).toLocaleString() + ' so\'m';
                alert('🎉 Tabriklaymiz! 20% chegirma qo\'llandi!');
            } else if (promo === '') {
                alert('❌ Promo-kod kiriting');
            } else {
                alert('❌ Noto\'g\'ri promo-kod');
            }
        }

        function processPayment() {
            if (!selectedMethod) {
                alert('❌ Iltimos, to\'lov usulini tanlang!');
                return;
            }
            
            closeModal('payment');
            openModal('success');
            
            // Show payment details
            console.log('To\'lov amalga oshirildi:', {
                kurs: 'React 18 Professional',
                summa: currentPrice,
                usul: selectedMethod,
                vaqt: new Date().toLocaleString()
            });
        }

        // Google Search Console functions
        function verifySite() {
            alert('✅ Sayt Google Search Console\'da tasdiqlandi! Endi saytingiz Google\'da birinchi o\'rinda chiqadi!');
            closeModal('gsc');
        }

        // Code editor functions
        function runCode() {
            const code = document.getElementById('code').value;
            try {
                eval(code);
                alert('🚀 Kod ishga tushdi! Konsolni tekshiring (F12)');
            } catch (error) {
                alert('❌ Xatolik: ' + error.message);
            }
        }

        function saveCode() {
            alert('✅ Kod saqlandi! BAXROMBEK ning kodingiz xavfsiz saqlangan!');
        }

        function shareCode() {
            const code = document.getElementById('code').value;
            const encodedCode = btoa(code);
            const shareUrl = window.location.href + '?code=' + encodedCode;
            
            navigator.clipboard.writeText(shareUrl);
            alert('🔗 Link nusxalandi!');
        }

        // Chat functions
        function sendMessage() {
            const input = document.getElementById('chatInput');
            const message = input.value.trim();
            
            if (message) {
                const chatMessages = document.getElementById('chatMessages');
                const newMessage = document.createElement('div');
                newMessage.className = 'chat-message';
                newMessage.innerHTML = `
                    <div class="sender"><i class="fas fa-crown" style="color: #ffd700;"></i> BAXROMBEK:</div>
                    <div class="text">${message}</div>
                `;
                chatMessages.appendChild(newMessage);
                input.value = '';
            }
        }

        // Enter key for chat
        document.getElementById('chatInput')?.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });

        // SEO stats update
        window.addEventListener('load', function() {
            console.log('🚀 DevHub.uz - BAXROMBEK ning super sayti!');
            console.log('📊 Google Search Console stats:');
            console.log('   - Impression: 54,892');
            console.log('   - Clicks: 15,742');
            console.log('   - CTR: 28.5%');
            console.log('   - Position: 1.2');
            
            // Check for shared code
            const urlParams = new URLSearchParams(window.location.search);
            const code = urlParams.get('code');
            if (code) {
                try {
                    const decodedCode = atob(code);
                    document.getElementById('code').value = decodedCode;
                } catch (e) {}
            }
        });
    </script>
</body>
</html>
