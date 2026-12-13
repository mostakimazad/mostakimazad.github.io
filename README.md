# G M Mostakim Azad — Portfolio

GitHub Pages-এর জন্য তৈরি স্ট্যাটিক পোর্টফোলিও সাইট। কোনো বিল্ড বা সার্ভার লাগে না।

## GitHub Pages-এ তোলার ধাপ

1. github.com-এ সাইন ইন করুন। ওপরে ডানে **+ > New repository** চাপুন।
2. Repository name হুবহু লিখুন: `আপনার-username.github.io` (যেমন username `mostakimazad` হলে `mostakimazad.github.io`)। **Public** রাখুন, তারপর **Create repository**।
3. **uploading an existing file** লিংকে চাপুন। এই ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার (index.html, 404.html, robots.txt, sitemap.xml, .nojekyll, assets) টেনে ছেড়ে দিন। নিচে **Commit changes** চাপুন।
   - zip ফাইল সরাসরি আপলোড করবেন না, আগে unzip করে ভেতরের ফাইলগুলো দিন।
4. **Settings > Pages**-এ যান। Source-এ **Deploy from a branch**, Branch-এ **main** আর **/(root)** বেছে **Save** দিন।
5. এক-দুই মিনিট পর `https://আপনার-username.github.io` ঠিকানায় সাইট চালু হবে।

## আপলোডের আগে যা বদলাবেন

- **GitHub username**: আপনার username `mostakimazad` আগেই `index.html`, `robots.txt` আর `sitemap.xml`-এ বসানো আছে, তাই সাইটের ঠিকানা হবে https://mostakimazad.github.io/ । username বদলালে এই তিন ফাইলে `mostakimazad.github.io` বদলে নতুনটা দিন।
- **CV**: `assets` ফোল্ডারে আপনার সিভি `G_M_Mostakim_Azad_CV.pdf` নামে রাখুন। না রাখলে "Download CV" বাটন নিজে থেকেই লুকিয়ে থাকবে। পাবলিক সাইটে বাসার ঠিকানা আর ফোন নম্বর ছাড়া একটা সংস্করণ দেওয়াই ভালো।
- **সোশ্যাল লিংক**: `index.html`-এ LinkedIn, GitHub, Facebook-এর `href="#"` বদলে আপনার প্রোফাইলের লিংক দিন। যেটার লিংক `#` থাকবে, সেটার আইকন সাইটে দেখাবে না।
- **প্রজেক্ট**: "Selected work" অংশে তিনটি নমুনা কার্ড আছে। প্রতিটির স্ক্রিনশট `assets/img/`-এ রেখে কার্ডের ছবি, নাম, লেখা আর লিংক বদলান (index.html-এ মন্তব্যে নিয়ম লেখা আছে)।
- **ইমেইল**: মূল ইমেইল `me@mostakimazad.com` ("Email me" বাটন, ওপরের ইমেইল আইকন আর Contact ফর্ম এখানে যায়), আর দ্বিতীয়টি `gmmostakimazad@gmail.com`। Contact অংশে দুটোই দেখা যায়, দুটোতেই ক্লিক করা যায়, আর পাশে "Copy" বাটন আছে, যাতে যাঁর কম্পিউটারে ইমেইল অ্যাপ সেট করা নেই তিনিও ঠিকানা কপি করে নিতে পারেন। বদলাতে চাইলে `index.html`-এ দুটো ঠিকানাই যেখানে যেখানে আছে সেখানে বদলান।
- **WhatsApp**: ডান পাশের নিচের কোনায় সব সময় একটা WhatsApp বাটন থাকে, আর হিরো অংশে ও Contact অংশেও WhatsApp বাটন আছে। সবগুলো `https://wa.me/8801618979790` লিংকে যায় (ফোনে WhatsApp অ্যাপ, কম্পিউটারে WhatsApp Desktop বা Web খোলে)। নম্বর বদলাতে `index.html`-এ `8801618979790` যেখানে যেখানে আছে, সব জায়গায় নতুন নম্বর দিন: দেশের কোড সহ, `+` আর স্পেস ছাড়া। লিংকের `?text=` অংশটা আগে থেকে লেখা মেসেজ, চাইলে বদলাতে পারেন।
- **ছবি**: হিরো অংশের ছবি `assets/img/g-m-mostakim-azad.webp` (আর পুরনো ব্রাউজারের জন্য `g-m-mostakim-azad.png`)। বদলাতে চাইলে স্বচ্ছ ব্যাকগ্রাউন্ডের ছবি একই নামে রাখুন।

## Google-এ নাম দিয়ে খুঁজলে সাইট আসার জন্য (SEO)

সাইটের ভেতরে যা করা আছে: টাইটেল, বড় শিরোনাম, বিবরণ, ছবির নাম ও বর্ণনা, Google-এর জন্য structured data (Person schema) সব জায়গায় "G M Mostakim Azad" নাম আছে, আর "GM Mostakim Azad", "Mostakim Azad", "জি এম মোস্তাকিম আজাদ", "মোস্তাকিম আজাদ" বিকল্প নাম হিসেবে দেওয়া। বাকিটা আপনাকে করতে হবে:

1. **ভালো username নিন:** GitHub username-এ নাম থাকলে সাহায্য করে, যেমন `gmmostakimazad` নিলে ঠিকানা হবে `gmmostakimazad.github.io`। তারপর তিনটা ফাইলে `YOUR-USERNAME` বদলান।
2. **Google Search Console:** https://search.google.com/search-console -এ গিয়ে **URL prefix**-এ সাইটের ঠিকানা দিন। যাচাইয়ের জন্য **HTML tag** বেছে নিন, যে `<meta name="google-site-verification" ...>` লাইনটা দেবে সেটা `index.html`-এ "Google Search Console" লেখা মন্তব্যের ঠিক নিচে বসিয়ে আবার আপলোড করুন, তারপর **Verify** চাপুন।
3. **Sitemap জমা দিন:** Search Console-এর **Sitemaps**-এ `sitemap.xml` লিখে **Submit** করুন। তারপর **URL inspection**-এ সাইটের ঠিকানা দিয়ে **Request indexing** চাপুন।
4. **সোশ্যাল প্রোফাইলে লিংক দিন:** Facebook, LinkedIn, GitHub প্রোফাইলের "Website" ঘরে সাইটের ঠিকানা দিন। আর সেই প্রোফাইলগুলোর লিংক `index.html`-এর structured data-তে `"sameAs": []`-এর ভেতরে দিন, যেমন `"sameAs": ["https://www.linkedin.com/in/...", "https://www.facebook.com/..."]`। অন্য জায়গা থেকে সাইটে যত লিংক আসবে, Google তত দ্রুত আর ওপরে দেখাবে।

সাধারণত কয়েক দিন থেকে কয়েক সপ্তাহের মধ্যে Google-এ আসে। প্রথম স্থানে আসবেই, এমন নিশ্চয়তা কেউ দিতে পারে না।

## রং বা ফন্ট বদলাতে চাইলে

`assets/css/style.css`-এর শুরুতে `--a1`, `--a2`, `--a3` রং আর `--font-display`, `--font-body` ফন্ট বদলালেই পুরো সাইটে বদলে যাবে।
