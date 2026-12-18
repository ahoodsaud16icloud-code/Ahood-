<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ملف الأداء الوظيفي | عهود الحصان</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --mint: #5cb8a5;
      --mint-dark: #257a69;
      --mint-soft: #dff2ed;
      --cream: #f6dfa8;
      --ink: #1f2937;
      --muted: #5b6472;
      --bg: #f8faf9;
      --card: #ffffff;
      --radius: 22px;
      --shadow: 0 10px 28px rgba(15, 23, 42, 0.07);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Cairo', sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.75;
    }

    /* شريط تنقل علوي ثابت */
    .sticky-nav {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid #e5e7eb;
    }
    .sticky-nav-inner {
      max-width: 880px;
      margin: 0 auto;
      padding: 10px 16px;
      display: flex;
      gap: 8px;
      overflow-x: auto;
      scrollbar-width: none;
    }
    .sticky-nav-inner::-webkit-scrollbar { display: none; }
    .nav-chip {
      text-decoration: none;
      color: var(--ink);
      background: var(--mint-soft);
      font-weight: 700;
      font-size: 0.85rem;
      padding: 6px 14px;
      border-radius: 999px;
      white-space: nowrap;
    }
    .nav-chip:hover { background: var(--mint); color: #fff; }

    .container {
      max-
