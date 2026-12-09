# COACHS2<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>COACHUP - Marketplace Coaching Sportif</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800;900&display=swap');
        body { font-family: 'Inter', sans-serif; }
        
        .card-hover {
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        .card-hover:hover {
            transform: translateY(-8px) scale(1.01);
        }
        
        .glow-primary {
            box-shadow: 0 0 40px -10px rgba(255, 90, 0, 0.3);
        }
        .glow-primary:hover {
            box-shadow: 0 0 60px -5px rgba(255, 90, 0, 0.5);
        }

        .fade-in {
            animation: fadeIn 0.8s ease-out forwards;
            opacity: 0;
            transform: translateY(20px);
        }
        @keyframes fadeIn {
            to { opacity: 1; transform: translateY(0); }
        }
        .delay-100 { animation-delay: 0.1s; }
        .delay-200 { animation-delay: 0.2s; }
        .delay-300 { animation-delay: 0.3s; }

        .modal-backdrop {
            backdrop-filter: blur(12px);
            background-color: rgba(0, 0, 0, 0.85);
        }
        .modal-content {
            animation: modalSlideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        @keyframes modalSlideUp {
            from { opacity: 0; transform: translateY(40px) scale(0.95); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }

        .input-field {
            background: #141414;
            border: 1px solid rgba(255,255,255,0.08);
            transition: all 0.2s;
        }
        .input-field:focus {
            outline: none;
            border-color: #FF5A00;
            box-shadow: 0 0 0 3px rgba(255, 90, 0, 0.15);
        }
    </style>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        background: '#050505',
                        surface: '#0A0A0A',
                        surfaceHighlight: '#141414',
                        primary: '#FF5A00',
                        primaryHover: '#E04E00',
                        textMuted: '#A1A1AA',
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-background text-white min-h-screen flex flex-col">

    <!-- Navigation -->
    <nav class="w-full py-6 px-6 md:px-12 flex justify-between items-center border-b border-white/5 sticky top-0 bg-background/80 backdrop-blur-md z-40">
        <div class="text-2xl font-black tracking-tighter flex items-center gap-2 cursor-pointer" onclick="window.scrollTo({top:0, behavior:'smooth'})">
            COACH<span class="text-primary">UP</span>
        </div>
        <div class="hidden md:flex gap-6 text-sm font-medium text-textMuted">
            <a href="#marketplace" class="hover:text-white transition-colors">Marketplace</a>
            <button onclick="openContactModal()" class="hover:text-white transition-colors">Espace Coach</button>
            <a href="#" class="hover:text-white transition-colors">Connexion</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <main class="flex-grow flex flex-col items-center justify-center p-6 md:p-12 max-w-7xl mx-auto w-full">
        
        <div class="text-center mb-16 fade-in">
            <h1 class="text-5xl md:text-7xl font-black tracking-tighter mb-4">
                Trouve ton coach.<br>
                <span class="text-transparent bg-clip-text bg-gradient-to-r from-white to-primary">Passe au niveau supérieur.</span>
            </h1>
            <p class="text-xl text-textMuted font-light max-w-2xl mx-auto">
                La marketplace sportive qui connecte les athlètes aux meilleurs professionnels du coaching.
            </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8 w-full">
            
            <!-- ESPACE CLIENT -->
            <div class="card-hover bg-surface border border-white/10 rounded-2xl p-8 md:p-10 flex flex-col justify-between h-full group cursor-pointer relative overflow-hidden fade-in delay-100" onclick="document.getElementById('marketplace').scrollIntoView({behavior: 'smooth'})">
                <div class="absolute top-0 right-0 w-40 h-40 bg-primary/10 rounded-full blur-3xl -mr-10 -mt-10 transition-all group-hover:bg-primary/20"></div>
                
                <div>
                    <div class="bg-primary/20 w-fit p-3 rounded-xl mb-6 text-primary group-hover:scale-110 transition-transform">
                        <i data-lucide="dumbbell" size="32"></i>
                    </div>
                    <h2 class="text-3xl font-bold mb-4">TU ES SPORTIF ?</h2>
                    <p class="text-textMuted text-lg mb-6 leading-relaxed">
                        Trouve gratuitement les meilleurs coachs sportifs et découvre des programmes adaptés à tes objectifs.
                    </p>
                    <ul class="text-textMuted space-y-3 mb-8">
                        <li class="flex items-center gap-3"><i data-lucide="check-circle" class="text-primary" size="18"></i> Recherche 100% gratuite</li>
                        <li class="flex items-center gap-3"><i data-lucide="check-circle" class="text-primary" size="18"></i> Contact direct avec les coachs</li>
                    </ul>
                </div>
                
                <button class="w-full bg-white text-background font-bold py-4 rounded-xl flex items-center justify-center gap-2 group-hover:bg-primary group-hover:text-white transition-all duration-300">
                    TROUVER MON COACH <i data-lucide="arrow-right" size="20"></i>
                </button>
            </div>

            <!-- ESPACE COACH -->
            <button onclick="openContactModal()" class="card-hover glow-primary bg-gradient-to-br from-surface to-surfaceHighlight border border-primary/30 rounded-2xl p-8 md:p-10 flex flex-col justify-between h-full group relative overflow-hidden fade-in delay-200 text-left">
                <div class="absolute top-0 right-0 w-40 h-40 bg-primary/20 rounded-full blur-3xl -mr-10 -mt-10 transition-all group-hover:bg-primary/30"></div>
                
                <div>
                    <div class="bg-primary w-fit p-3 rounded-xl mb-6 text-white group-hover:scale-110 transition-transform shadow-lg shadow-primary/30">
                        <i data-lucide="trending-up" size="32"></i>
                    </div>
                    <h2 class="text-3xl font-bold mb-4 text-white">TU ES COACH SPORTIF ?</h2>
                    <p class="text-textMuted text-lg mb-6 leading-relaxed">
                        Développe ta visibilité, présente tes programmes et trouve de nouveaux clients grâce à COACHUP.
                    </p>
                    <ul class="text-textMuted space-y-3 mb-8">
                        <li class="flex items-center gap-3"><i data-lucide="check-circle" class="text-primary" size="18"></i> Marketplace dédiée aux pros</li>
                        <li class="flex items-center gap-3"><i data-lucide="check-circle" class="text-primary" size="18"></i> Outils de gestion et statistiques</li>
                    </ul>
                </div>
                
                <div class="w-full bg-primary text-white font-bold py-4 rounded-xl flex items-center justify-center gap-2 group-hover:bg-primaryHover transition-all duration-300 shadow-lg shadow-primary/20">
                    DÉCOUVRIR LES OFFRES <i data-lucide="arrow-right" size="20"></i>
                </div>
            </button>

        </div>

        <!-- MARKETPLACE -->
        <div id="marketplace" class="w-full mt-24 fade-in delay-300">
            <div class="flex items-center justify-between mb-8 flex-wrap gap-4">
                <h3 class="text-2xl font-bold flex items-center gap-2">
                    <i data-lucide="search" class="text-primary"></i> Nos coachs
                </h3>
                <div class="flex gap-2 overflow-x-auto pb-2">
                    <span class="px-3 py-1 bg-surface border border-white/10 rounded-full text-xs text-textMuted whitespace-nowrap">Musculation</span>
                    <span class="px-3 py-1 bg-surface border border-white/10 rounded-full text-xs text-textMuted whitespace-nowrap">Course à pied</span>
                    <span class="px-3 py-1 bg-surface border border-white/10 rounded-full text-xs text-textMuted whitespace-nowrap">Cross-training</span>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Coach 1 -->
                <div class="bg-surface border border-white/5 rounded-2xl overflow-hidden hover:border-primary/50 transition-all group cursor-pointer" onclick="openModal('lucas')">
                    <div class="relative h-48 bg-gray-800">
                        <img src="https://images.unsplash.com/photo-1567013127542-490d757e51fc?auto=format&fit=crop&w=800&q=80" alt="Coach" class="w-full h-full object-cover opacity-80 group-hover:opacity-100 transition-opacity">
                        <div class="absolute top-4 left-4">
                            <span class="bg-primary text-white text-[10px] font-bold px-2 py-1 rounded-md uppercase tracking-wider flex items-center gap-1"><i data-lucide="star" size="10" fill="white"></i> Premium</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h4 class="text-xl font-bold mb-1">Lucas Martin</h4>
                        <p class="text-primary text-sm font-medium mb-3">Musculation & Prise de masse</p>
                        <p class="text-textMuted text-sm mb-4 line-clamp-2">Spécialisé dans l'hypertrophie et la force. Méthodes éprouvées pour des résultats durables.</p>
                        <button class="w-full bg-primary/10 hover:bg-primary text-primary hover:text-white font-medium py-2 rounded-lg text-sm transition-colors border border-primary/30">
                            Voir le profil
                        </button>
                    </div>
                </div>

                <!-- Coach 2 -->
                <div class="bg-surface border border-white/5 rounded-2xl overflow-hidden hover:border-primary/50 transition-all group cursor-pointer" onclick="openModal('enzo')">
                    <div class="relative h-48 bg-gray-800">
                        <img src="https://images.unsplash.com/photo-1594381898411-846e7d193883?auto=format&fit=crop&w=800&q=80" alt="Coach" class="w-full h-full object-cover opacity-80 group-hover:opacity-100 transition-opacity">
                    </div>
                    <div class="p-6">
                        <h4 class="text-xl font-bold mb-1">Enzo Bernard</h4>
                        <p class="text-primary text-sm font-medium mb-3">Street Workout</p>
                        <p class="text-textMuted text-sm mb-4 line-clamp-2">Expert en calisthenics et mouvements au poids du corps. Du débutant au muscle-up.</p>
                        <button class="w-full bg-primary/10 hover:bg-primary text-primary hover:text-white font-medium py-2 rounded-lg text-sm transition-colors border border-primary/30">
                            Voir le profil
                        </button>
                    </div>
                </div>

                <!-- Coach 3 -->
                <div class="bg-surface border border-primary/20 rounded-2xl overflow-hidden hover:border-primary/50 transition-all group cursor-pointer relative" onclick="openModal('thomas')">
                    <div class="absolute top-0 right-0 bg-primary text-white text-[10px] font-bold px-3 py-1 rounded-bl-xl uppercase tracking-wider z-10">Sponsorisé</div>
                    <div class="relative h-48 bg-gray-800">
                        <img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?auto=format&fit=crop&w=800&q=80" alt="Coach" class="w-full h-full object-cover opacity-80 group-hover:opacity-100 transition-opacity">
                        <div class="absolute top-4 left-4">
                            <span class="bg-purple-600 text-white text-[10px] font-bold px-2 py-1 rounded-md uppercase tracking-wider flex items-center gap-1"><i data-lucide="zap" size="10" fill="white"></i> Boost</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h4 class="text-xl font-bold mb-1">Thomas Garcia</h4>
                        <p class="text-primary text-sm font-medium mb-3">Préparation Physique</p>
                        <p class="text-textMuted text-sm mb-4 line-clamp-2">Préparation physique pour athlètes de haut niveau et remise en forme personnalisée.</p>
                        <button class="w-full bg-primary/10 hover:bg-primary text-primary hover:text-white font-medium py-2 rounded-lg text-sm transition-colors border border-primary/30">
                            Voir le profil
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="border-t border-white/5 bg-surface mt-12">
        <div class="max-w-7xl mx-auto px-6 py-12">
            <div class="flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-textMuted">
                <p>© 2026 COACHUP. Tous droits réservés.</p>
                <div class="flex gap-6">
                    <a href="mailto:tyslag3@gmail.com" class="hover:text-primary transition-colors">tyslag3@gmail.com</a>
                    <a href="https://yans.website" target="_blank" class="hover:text-primary transition-colors">yans.website</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- MODALE PROFIL COACH -->
    <div id="coachModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" onclick="closeModal(event)">
        <div class="bg-surface border border-white/10 rounded-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto modal-content relative" onclick="event.stopPropagation()">
            <button onclick="closeModal()" class="absolute top-4 right-4 z-10 bg-black/50 hover:bg-primary text-white p-2 rounded-full transition-colors backdrop-blur-sm">
                <i data-lucide="x" size="20"></i>
            </button>
            <div id="modalContent"></div>
        </div>
    </div>

    <!-- MODALE INDISPONIBILITÉ CONTACT COACH -->
    <div id="unavailableModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" onclick="closeUnavailableModal(event)">
        <div class="bg-surface border border-white/10 rounded-2xl w-full max-w-md modal-content relative overflow-hidden" onclick="event.stopPropagation()">
            <button onclick="closeUnavailableModal()" class="absolute top-4 right-4 z-10 bg-black/50 hover:bg-primary text-white p-2 rounded-full transition-colors backdrop-blur-sm">
                <i data-lucide="x" size="20"></i>
            </button>
            
            <div class="p-8 text-center">
                <div class="w-20 h-20 bg-yellow-500/20 rounded-full flex items-center justify-center mx-auto mb-6">
                    <i data-lucide="alert-circle" size="40" class="text-yellow-500"></i>
                </div>
                <h2 class="text-2xl font-black text-white mb-3">Contact indisponible</h2>
                <p class="text-textMuted text-base leading-relaxed mb-6">
                    Les contacts de ce coach ne sont pas disponibles actuellement.
                </p>
                <p class="text-textMuted text-sm mb-8">
                    Nous travaillons activement pour rendre ce coach joignable via la plateforme. Revenez bientôt !
                </p>
                <button onclick="closeUnavailableModal()" class="w-full bg-white/5 hover:bg-white/10 text-white font-bold py-3 rounded-xl border border-white/10 transition-colors">
                    Fermer
                </button>
            </div>
        </div>
    </div>

    <!-- MODALE CONTACT COACHUP (pour les coachs qui veulent rejoindre) -->
    <div id="contactModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" onclick="closeContactModal(event)">
        <div class="bg-surface border border-primary/30 rounded-2xl w-full max-w-md modal-content relative overflow-hidden" onclick="event.stopPropagation()">
            
            <div class="relative bg-gradient-to-br from-primary to-primaryHover p-8 text-center">
                <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22%3E%3Ccircle cx=%2220%22 cy=%2220%22 r=%222%22 fill=%22white%22 opacity=%220.1%22/%3E%3Ccircle cx=%2280%22 cy=%2260%22 r=%223%22 fill=%22white%22 opacity=%220.1%22/%3E%3Ccircle cx=%2240%22 cy=%2280%22 r=%221.5%22 fill=%22white%22 opacity=%220.1%22/%3E%3C/svg%3E')] opacity-50"></div>
                <button onclick="closeContactModal()" class="absolute top-4 right-4 text-white/80 hover:text-white p-2 rounded-full hover:bg-white/10 transition-colors">
                    <i data-lucide="x" size="20"></i>
                </button>
                <div class="relative">
                    <div class="w-16 h-16 bg-white/20 backdrop-blur rounded-2xl flex items-center justify-center mx-auto mb-4 border border-white/30">
                        <i data-lucide="trending-up" size="32" class="text-white"></i>
                    </div>
                    <h2 class="text-2xl font-black text-white mb-2">Rejoins COACHUP</h2>
                    <p class="text-white/90 text-sm">Développe ta visibilité et trouve de nouveaux clients</p>
                </div>
            </div>

            <div class="p-6 md:p-8">
                
                <div class="space-y-3 mb-6">
                    <a href="https://yans.website" target="_blank" class="flex items-center gap-4 p-4 bg-surfaceHighlight hover:bg-primary/10 border border-white/5 hover:border-primary/50 rounded-xl transition-all group">
                        <div class="w-12 h-12 bg-gradient-to-br from-purple-500 to-pink-500 rounded-xl flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform">
                            <i data-lucide="instagram" size="22" class="text-white"></i>
                        </div>
                        <div class="flex-grow">
                            <div class="font-bold text-white text-sm">Contactez-nous sur Instagram</div>
                            <div class="text-textMuted text-xs">via yans.website</div>
                        </div>
                        <i data-lucide="external-link" size="16" class="text-textMuted group-hover:text-primary transition-colors"></i>
                    </a>

                    <a href="mailto:tyslag3@gmail.com" class="flex items-center gap-4 p-4 bg-surfaceHighlight hover:bg-primary/10 border border-white/5 hover:border-primary/50 rounded-xl transition-all group">
                        <div class="w-12 h-12 bg-gradient-to-br from-primary to-primaryHover rounded-xl flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform">
                            <i data-lucide="mail" size="22" class="text-white"></i>
                        </div>
                        <div class="flex-grow">
                            <div class="font-bold text-white text-sm">Envoyez-nous un email</div>
                            <div class="text-textMuted text-xs">tyslag3@gmail.com</div>
                        </div>
                        <i data-lucide="external-link" size="16" class="text-textMuted group-hover:text-primary transition-colors"></i>
                    </a>
                </div>

                <div class="flex items-center gap-3 my-6">
                    <div class="flex-grow h-px bg-white/10"></div>
                    <span class="text-xs text-textMuted uppercase tracking-wider">ou écrivez-nous</span>
                    <div class="flex-grow h-px bg-white/10"></div>
                </div>

                <form onsubmit="handleSubmit(event)" class="space-y-3">
                    <div>
                        <input type="text" placeholder="Votre nom" required class="input-field w-full px-4 py-3 rounded-xl text-white text-sm placeholder-textMuted">
                    </div>
                    <div>
                        <input type="email" placeholder="Votre email" required class="input-field w-full px-4 py-3 rounded-xl text-white text-sm placeholder-textMuted">
                    </div>
                    <div>
                        <textarea placeholder="Parlez-nous de votre activité..." rows="3" required class="input-field w-full px-4 py-3 rounded-xl text-white text-sm placeholder-textMuted resize-none"></textarea>
                    </div>
                    <button type="submit" class="w-full bg-primary hover:bg-primaryHover text-white font-bold py-3 rounded-xl transition-all flex items-center justify-center gap-2 shadow-lg shadow-primary/20">
                        Envoyer ma demande <i data-lucide="send" size="16"></i>
                    </button>
                </form>

                <p class="text-center text-xs text-textMuted mt-6">
                    Réponse sous 24h • Devis gratuit
                </p>
            </div>
        </div>
    </div>

    <script>
        lucide.createIcons();

        const coachesData = {
            lucas: {
                name: "Lucas Martin",
                spec: "Musculation & Prise de masse",
                image: "https://images.unsplash.com/photo-1567013127542-490d757e51fc?auto=format&fit=crop&w=800&q=80",
                bio: "Passionné par l'hypertrophie et la force athlétique, j'accompagne mes clients vers un physique solide et durable grâce à des méthodes éprouvées et une approche scientifique de l'entraînement.",
                experience: "5 ans",
                programs: [
                    { title: "Hypertrophie Niveau 1", duration: "8 semaines", price: "29,99 €", level: "Débutant" },
                    { title: "Force & Masse Avancé", duration: "12 semaines", price: "49,99 €", level: "Avancé" }
                ],
                badge: "Premium"
            },
            enzo: {
                name: "Enzo Bernard",
                spec: "Street Workout & Calisthenics",
                image: "https://images.unsplash.com/photo-1594381898411-846e7d193883?auto=format&fit=crop&w=800&q=80",
                bio: "Expert en mouvements au poids du corps. Mon objectif : vous aider à maîtriser votre propre corps dans l'espace, du premier tract assisté au muscle-up et au planche.",
                experience: "4 ans",
                programs: [
                    { title: "Fondamentaux Calisthenics", duration: "6 semaines", price: "19,99 €", level: "Débutant" },
                    { title: "Vers le Muscle-Up", duration: "10 semaines", price: "34,99 €", level: "Intermédiaire" }
                ],
                badge: "Standard"
            },
            thomas: {
                name: "Thomas Garcia",
                spec: "Préparation Physique",
                image: "https://images.unsplash.com/photo-1517836357463-d25dfeac3438?auto=format&fit=crop&w=800&q=80",
                bio: "Préparateur physique spécialisé dans la performance athlétique et la prévention des blessures. J'accompagne athlètes confirmés et sportifs loisirs vers leurs objectifs.",
                experience: "7 ans",
                programs: [
                    { title: "Prépa Physique Générale", duration: "4 semaines", price: "39,99 €", level: "Tous niveaux" },
                    { title: "Explosivité & Vitesse", duration: "6 semaines", price: "44,99 €", level: "Intermédiaire" }
                ],
                badge: "Boost"
            }
        };

        function openModal(coachId) {
            const coach = coachesData[coachId];
            if (!coach) return;

            const modal = document.getElementById('coachModal');
            const content = document.getElementById('modalContent');

            content.innerHTML = `
                <div class="relative h-64 md:h-80">
                    <img src="${coach.image}" alt="${coach.name}" class="w-full h-full object-cover rounded-t-2xl">
                    <div class="absolute inset-0 bg-gradient-to-t from-surface to-transparent"></div>
                    <div class="absolute bottom-4 left-6 right-6">
                        <div class="flex items-center gap-2 mb-2">
                            ${coach.badge === 'Premium' ? '<span class="bg-primary text-white text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">★ Premium</span>' : ''}
                            ${coach.badge === 'Boost' ? '<span class="bg-purple-600 text-white text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">⚡ Boost</span>' : ''}
                        </div>
                        <h2 class="text-3xl md:text-4xl font-black text-white">${coach.name}</h2>
                        <p class="text-primary font-medium text-lg">${coach.spec}</p>
                    </div>
                </div>
                
                <div class="p-6 md:p-8">
                    <div class="flex items-center gap-4 mb-6 text-sm text-textMuted border-b border-white/5 pb-6">
                        <span class="flex items-center gap-1"><i data-lucide="briefcase" size="16"></i> ${coach.experience} d'expérience</span>
                        <span class="flex items-center gap-1"><i data-lucide="map-pin" size="16"></i> France</span>
                    </div>

                    <h3 class="text-xl font-bold mb-3">À propos</h3>
                    <p class="text-textMuted leading-relaxed mb-8">${coach.bio}</p>

                    <h3 class="text-xl font-bold mb-4">Programmes disponibles</h3>
                    <div class="space-y-3 mb-8">
                        ${coach.programs.map(prog => `
                            <div class="bg-surfaceHighlight border border-white/5 rounded-xl p-4 flex justify-between items-center hover:border-primary/30 transition-colors">
                                <div>
                                    <h4 class="font-bold text-white">${prog.title}</h4>
                                    <div class="flex gap-3 mt-1 text-xs text-textMuted">
                                        <span class="bg-white/5 px-2 py-0.5 rounded">${prog.duration}</span>
                                        <span class="bg-white/5 px-2 py-0.5 rounded">${prog.level}</span>
                                    </div>
                                </div>
                                <div class="text-right">
                                    <div class="text-xl font-bold text-primary">${prog.price}</div>
                                    <button class="text-xs text-white bg-white/10 hover:bg-primary px-3 py-1 rounded mt-1 transition-colors">Détails</button>
                                </div>
                            </div>
                        `).join('')}
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <button onclick="openUnavailableModal()" class="w-full bg-white/5 hover:bg-white/10 text-white font-bold py-3 rounded-xl border border-white/10 transition-colors flex items-center justify-center gap-2">
                            <i data-lucide="message-circle" size="18"></i> Contacter ce coach
                        </button>
                        <button class="w-full bg-primary hover:bg-primaryHover text-white font-bold py-3 rounded-xl transition-colors flex items-center justify-center gap-2 shadow-lg shadow-primary/20">
                            <i data-lucide="shopping-cart" size="18"></i> Voir les programmes
                        </button>
                    </div>
                </div>
            `;

            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
            lucide.createIcons();
        }

        function closeModal(event) {
            if (event && event.target !== event.currentTarget && event.type === 'click') return;
            const modal = document.getElementById('coachModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = 'auto';
        }

        function openUnavailableModal() {
            closeModal();
            setTimeout(() => {
                const modal = document.getElementById('unavailableModal');
                modal.classList.remove('hidden');
                modal.classList.add('flex');
                document.body.style.overflow = 'hidden';
                lucide.createIcons();
            }, 200);
        }

        function closeUnavailableModal(event) {
            if (event && event.target !== event.currentTarget && event.type === 'click') return;
            const modal = document.getElementById('unavailableModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = 'auto';
        }

        function openContactModal() {
            const modal = document.getElementById('contactModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
            lucide.createIcons();
        }

        function closeContactModal(event) {
            if (event && event.target !== event.currentTarget && event.type === 'click') return;
            const modal = document.getElementById('contactModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = 'auto';
        }

        function handleSubmit(event) {
            event.preventDefault();
            const btn = event.target.querySelector('button[type="submit"]');
            const originalHTML = btn.innerHTML;
            btn.innerHTML = '<i data-lucide="check" size="16"></i> Demande envoyée !';
            btn.classList.remove('bg-primary', 'hover:bg-primaryHover');
            btn.classList.add('bg-green-600');
            lucide.createIcons();
            setTimeout(() => {
                closeContactModal();
                btn.innerHTML = originalHTML;
                btn.classList.add('bg-primary', 'hover:bg-primaryHover');
                btn.classList.remove('bg-green-600');
                event.target.reset();
                lucide.createIcons();
            }, 1800);
        }

        document.addEventListener('keydown', function(event) {
            if (event.key === "Escape") {
                closeModal();
                closeUnavailableModal();
                closeContactModal();
            }
        });
    </script>
</body>
</html>
