<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mahad | Graphic Designer & Web Developer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; background-color: #0a0a0a; color: #ffffff; scroll-behavior: smooth; overflow-x: hidden; }
        .section-line { border-bottom: 1px solid #262626; }
        .portfolio-card { transition: all 0.4s ease; }
        .portfolio-card:hover { transform: translateY(-10px); }
        .portfolio-card:hover img { transform: scale(1.1); filter: grayscale(0); }
        .img-container { overflow: hidden; border-radius: 8px; background-color: #1a1a1a; aspect-ratio: 1/1; }
        .img-container img { width: 100%; height: 100%; object-fit: cover; transition: 0.6s; filter: grayscale(40%); }
        
        /* Profile Image Fix */
        .profile-box { width: 100%; max-width: 380px; aspect-ratio: 3/4; overflow: hidden; border-radius: 15px; border: 1px solid #333; }
        .profile-box img { width: 100%; height: 100%; object-fit: cover; }

        .wave { animation: wave-animation 2.5s infinite; transform-origin: 70% 70%; display: inline-block; }
        @keyframes wave-animation {
            0% { transform: rotate( 0.0deg) } 10% { transform: rotate(14.0deg) } 20% { transform: rotate(-8.0deg) }
            30% { transform: rotate(14.0deg) } 40% { transform: rotate(-4.0deg) } 50% { transform: rotate(10.0deg) }
            60% { transform: rotate( 0.0deg) } 100% { transform: rotate( 0.0deg) }
        }
    </style>
</head>
<body>

    <nav class="sticky top-0 z-50 bg-[#0a0a0a]/90 backdrop-blur-md section-line px-6 py-5">
        <div class="max-w-6xl mx-auto flex justify-between items-center">
            <div class="flex space-x-6 uppercase font-bold text-[10px] tracking-widest text-neutral-400">
                <a href="#about" class="hover:text-blue-500 transition">About</a>
                <a href="#portfolio" class="hover:text-blue-500 transition">Works</a>
                <a href="#contact" class="hover:text-blue-500 transition">Contact</a>
            </div>
        </div>
    </nav>

    <section id="about" class="py-16 md:py-28 px-6 max-w-6xl mx-auto section-line">
        <div class="flex flex-col-reverse md:flex-row items-center gap-12">
            <div class="flex-1 animate__animated animate__fadeInLeft text-center md:text-left">
                <h1 class="text-5xl md:text-8xl font-bold leading-tight mb-4">
                    Hi <span class="wave">👋</span>, I'm Mahad
                </h1>
                <h2 class="text-blue-500 font-bold tracking-[0.3em] uppercase text-xs md:text-sm mb-8 italic">Graphic Designer & Web Developer</h2>
                <p class="text-neutral-400 text-lg leading-relaxed mb-10 max-w-xl">
                    I am a professional **Graphic Designer** and **Web Developer**. I specialize in designing high-quality **logos, banners, social media posts**, and more. I am passionate about creating visually stunning designs that make an impact.
                </p>
                <div class="flex flex-col md:flex-row gap-6 items-center justify-center md:justify-start">
                    <a href="https://wa.me/252634546177" class="bg-blue-600 hover:bg-blue-700 text-white px-10 py-4 rounded-sm font-bold transition flex items-center gap-2">
                        <i class="fab fa-whatsapp text-xl"></i> HIRE ME
                    </a>
                    <div class="flex gap-6 text-2xl text-neutral-500">
                        <a href="https://www.facebook.com/profile.php?id=100083316761924" class="hover:text-white transition"><i class="fab fa-facebook"></i></a>
                        <a href="https://tiktok.com/@workflow07" class="hover:text-white transition"><i class="fab fa-tiktok"></i></a>
                        <a href="mailto:mahadayaanle31@gmail.com" class="hover:text-white transition"><i class="fas fa-envelope"></i></a>
                    </div>
                </div>
            </div>
            <div class="w-full md:w-2/5 flex justify-center animate__animated animate__zoomIn">
                <div class="profile-box shadow-2xl">
                    <img src="https://i.postimg.cc/KvvNcmBj/mahadayaanle31-jpj.jpg" alt="Mahad Profile">
                </div>
            </div>
        </div>
    </section>

    <section id="portfolio" class="py-20 px-6 max-w-6xl mx-auto">
        <div class="mb-16 text-center md:text-left">
            <h2 class="text-blue-500 font-bold tracking-[0.5em] uppercase text-[10px] mb-2">My Showcase</h2>
            <h3 class="text-4xl md:text-5xl font-bold">Featured Projects</h3>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-10">
            <div class="portfolio-card group">
                <div class="img-container">
                    <img src="https://i.pinimg.com/736x/be/f6/bd/bef6bdf5f55e42a6a4913bc013493b90.jpg" alt="Design 1">
                </div>
                <h4 class="mt-5 text-lg font-bold uppercase tracking-tight">Branding Identity</h4>
                <p class="text-neutral-500 text-xs mt-1 uppercase tracking-widest">Logo Design</p>
            </div>

            <div class="portfolio-card group">
                <div class="img-container">
                    <img src="https://i.pinimg.com/736x/5b/47/47/5b4747e8fe2366baccdb47d2d417b85d.jpg" alt="Design 2">
                </div>
                <h4 class="mt-5 text-lg font-bold uppercase tracking-tight">Social Media Kit</h4>
                <p class="text-neutral-500 text-xs mt-1 uppercase tracking-widest">Digital Marketing</p>
            </div>

            <div class="portfolio-card group">
                <div class="img-container">
                    <img src="https://i.pinimg.com/1200x/cb/97/56/cb9756c194870484489b8bb1b4781684.jpg" alt="Design 3">
                </div>
                <h4 class="mt-5 text-lg font-bold uppercase tracking-tight">Corporate Graphics</h4>
                <p class="text-neutral-500 text-xs mt-1 uppercase tracking-widest">Branding</p>
            </div>

            <div class="portfolio-card group">
                <div class="img-container">
                    <img src="https://i.pinimg.com/736x/3f/34/cd/3f34cd11eab78228fbbbd01d0951f13c.jpg" alt="Design 4">
                </div>
                <h4 class="mt-5 text-lg font-bold uppercase tracking-tight">Professional Banner</h4>
                <p class="text-neutral-500 text-xs mt-1 uppercase tracking-widest">Advertising</p>
            </div>

            <div class="portfolio-card group">
                <div class="img-container">
                    <img src="https://i.pinimg.com/736x/20/fd/f2/20fdf294e2305e38cc14487485bb73e0.jpg" alt="Design 5">
                </div>
                <h4 class="mt-5 text-lg font-bold uppercase tracking-tight">Visual Concept</h4>
                <p class="text-neutral-500 text-xs mt-1 uppercase tracking-widest">Creative Arts</p>
            </div>

            <div class="portfolio-card group">
                <div class="img-container">
                    <img src="https://i.pinimg.com/736x/e2/a7/a3/e2a7a3c82263a316d9104415fcb0b734.jpg" alt="Design 6">
                </div>
                <h4 class="mt-5 text-lg font-bold uppercase tracking-tight">Modern UI Layout</h4>
                <p class="text-neutral-500 text-xs mt-1 uppercase tracking-widest">Web Design</p>
            </div>

            <div class="portfolio-card group">
                <div class="img-container">
                    <img src="https://i.pinimg.com/1200x/3f/7f/c5/3f7fc5035d6f7d7038db4a6be69f40d5.jpg" alt="Design 7">
                </div>
                <h4 class="mt-5 text-lg font-bold uppercase tracking-tight">Marketing Poster</h4>
                <p class="text-neutral-500 text-xs mt-1 uppercase tracking-widest">Promotion</p>
            </div>
        </div>
    </section>

    <footer id="contact" class="py-24 px-6 border-t border-neutral-900 bg-[#080808]">
        <div class="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-12 text-center md:text-left">
            <div class="space-y-6">
                <h2 class="text-4xl md:text-5xl font-bold">Let's build <br><span class="text-blue-600 italic">something great.</span></h2>
                <div class="space-y-4">
                    <p class="text-blue-500 font-bold text-xl"><i class="fas fa-envelope mr-2"></i> mahadayaanle31@gmail.com</p>
                    <p class="text-neutral-400 text-lg"><i class="fab fa-whatsapp mr-2"></i> 0634546177</p>
                </div>
            </div>
            <div class="flex flex-col gap-5 items-center md:items-end">
                <a href="https://www.facebook.com/profile.php?id=100083316761924" class="text-neutral-500 hover:text-blue-500 transition text-lg font-bold">FACEBOOK <i class="fab fa-facebook ml-2"></i></a>
                <a href="https://tiktok.com/@workflow07" class="text-neutral-500 hover:text-pink-500 transition text-lg font-bold">TIKTOK <i class="fab fa-tiktok ml-2"></i></a>
                <a href="https://wa.me/252634546177" class="text-neutral-500 hover:text-green-500 transition text-lg font-bold">WHATSAPP <i class="fab fa-whatsapp ml-2"></i></a>
            </div>
        </div>
        <div class="mt-20 text-center text-[10px] text-neutral-700 tracking-[0.5em] uppercase">
            © 2026 Mahad Portfolio.
        </div>
    </footer>

</body>
</html>
