<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Vip Hair</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* CSS Custom para cores personalizadas */
        .bege-claro { background-color: #F5F5DC; color: #3E2723; } /* Bege claro como fundo primário */
        .dourado { color: #FFD700; } /* Dourado para destaques */
        .dourado-bg { background-color: #FFD700; color: #3E2723; }
        body { font-family: 'Playfair Display', serif; /* Fonte elegante para luxo */ }
        h1, h2, h3 { font-family: 'Cinzel', serif; }
        /* Animações sutis para luxo */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .fade-in { animation: fadeIn 1s ease-out; }
        /* Responsive adjustments */
        @media (max-width: 768px) {
            .hero-section { flex-direction: column; }
        }
    </style>
    <!-- Importando Google Fonts para elegância -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet" />
    <!-- Importando Font Awesome para ícones -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" />
</head>
<body class="bege-claro">
    <!-- Header com Navegação e Logo -->
    <header class="dourado-bg shadow-lg">
        <nav class="container mx-auto px-4 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold dourado">
                <i class="fas fa-spa mr-2"></i> Luxe Elegance
            </div>
            <ul class="hidden md:flex space-x-6 items-center" id="desktop-menu">
                <li><a href="#inicio" class="hover:text-white transition">Início</a></li>
                <li><a href="#sobre" class="hover:text-white transition">Sobre Nós</a></li>
                <li><a href="#servicos" class="hover:text-white transition">Serviços</a></li>
                <li><a href="#galeria" class="hover:text-white transition">Galeria</a></li>
                <li><a href="#depoimentos" class="hover:text-white transition">Depoimentos</a></li>
                <li><a href="#contato" class="hover:text-white transition">Contato</a></li>
                <li>
                    <a href="https://www.trinks.com/viphairjp-" target="_blank" rel="noopener noreferrer" 
                       class="bg-yellow text-dourado px-4 py-2 rounded-full font-semibold hover:bg-yellow-400 hover:text-green transition duration-300">
                        Agendar Agora
                    </a>
                </li>
            </ul>
            <button class="md:hidden" id="menu-toggle" aria-label="Abrir menu">
                <i class="fas fa-bars"></i>
            </button>
        </nav>
        <ul class="md:hidden bg-dourado text-center py-4 hidden" id="mobile-menu">
            <li class="py-2"><a href="#inicio" class="block hover:text-white">Início</a></li>
            <li class="py-2"><a href="#sobre" class="block hover:text-white">Sobre Nós</a></li>
            <li class="py-2"><a href="#servicos" class="block hover:text-white">Serviços</a></li>
            <li class="py-2"><a href="#galeria" class="block hover:text-white">Galeria</a></li>
            <li class="py-2"><a href="#depoimentos" class="block hover:text-white">Depoimentos</a></li>
            <li class="py-2"><a href="#contato" class="block hover:text-white">Contato</a></li>
            <li class="py-2">
                <a href="https://www.trinks.com/viphairjp-" target="_blank" rel="noopener noreferrer" 
                   class="inline-block bg-yellow text-dourado px-6 py-3 rounded-full font-semibold hover:bg-yellow-400 hover:text-green transition duration-300">
                </a>
            </li>
        </ul>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="hero-section flex items-center justify-center min-h-screen bg-gradient-to-r from-bege-claro to-white relative overflow-hidden">
        <div class="container mx-auto px-4 text-center fade-in">
            <h1 class="text-4xl md:text-6xl font-bold text-gray-800 mb-6">Bem-vindo a Vip Hair</h1>
            <p class="text-xl md:text-2xl text-gray-600 mb-8 max-w-2xl mx-auto">
                Experimente o auge do luxo em cuidados de beleza. Tratamentos personalizados que realçam sua beleza natural em um ambiente sofisticado.
            </p>
            <a href="https://www.trinks.com/viphairjp-" target="_blank" rel="noopener noreferrer" class="bg-dourado text-black px-8 py-4 rounded-full text-lg font-bold hover:bg-yellow-400 transition duration-300 inline-block mb-8">
            </a>
        </div>
        <div class="absolute inset-0 opacity-20">
            <img src="https://imgur.com/a/z7z3XZV" />
        </div>
    </section>

    <!-- Sobre Nós -->
    <section id="sobre" class="py-16 px-4">
        <div class="container mx-auto text-center">
            <h2 class="text-3xl font-bold text-gray-800 mb-6 dourado">Sobre a Vip Hair</h2>
            <p class="text-lg text-gray-700 max-w-3xl mx-auto mb-8">
                Fundado em 2010, a Vip hair é o destino premium para cuidados de beleza na cidade. Somo os únicos a proporcionar uma experiência totalmente inovadora através da nossa Bancada Livre, temos uma equipe de profissionais altamente qualificados e produtos de alta qualidade, oferecemos uma experiência de luxo inigualável. Nosso compromisso é com a excelência, personalização e satisfação total dos nossos clientes.
            </p>
            <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/d8177481-7138-4e45-9ec3-b39b9e6fd20c.png" alt="Interior of the Vip Hair beauty salon showcasing a team of skilled stylists working on clients, with beige cream walls featuring gold accents, modern equipment stations, and a welcoming seating area with magazines and refreshments" class="w-full max-w-md mx-auto rounded-lg shadow-xl" />
        </div>
    </section>

    <!-- Serviços -->
    <section id="servicos" class="py-16 px-4">
        <div class="container mx-auto">
            <h2 class="text-3xl font-bold text-center text-gray-800 mb-12 dourado">Nossos Serviços Premium</h2>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="text-center p-6 rounded-lg shadow-lg bg-white hover:shadow-2xl transition duration-300 fade-in">
                    <i class="fas fa-cut text-4xl dourado mb-4"></i>
                    <h3 class="text-xl font-semibold mb-2">Cortes e Estilização</h3>
                    <p class="text-gray-600">Cortes modernos e estilizações personalizadas com técnicas avançadas.</p>
                    <div class="mt-4">
                        <img src="https://imgur.com/a/z7z3XZV" />
                    </div>
                </div>
                <div class="text-center p-6 rounded-lg shadow-lg bg-white hover:shadow-2xl transition duration-300 fade-in">
                    <i class="fas fa-hand-sparkles text-4xl dourado mb-4"></i>
                    <h3 class="text-xl font-semibold mb-2">Manicure e Pedicure</h3>
                    <p class="text-gray-600">Tratamentos completos para unhas, com esmaltes de luxo e hidratação.</p>
                    <div class="mt-4">
                        <img src="https://imgur.com/a/z7z3XZV" />
                    </div>
                </div>
                <div class="text-center p-6 rounded-lg shadow-lg bg-white hover:shadow-2xl transition duration-300 fade-in">
                    <i class="fas fa-spa text-4xl dourado mb-4"></i>
                    <h3 class="text-xl font-semibold mb-2">Tratamentos Faciais</h3>
                    <p class="text-gray-600">Máscaras exclusivas e rituais de rejuvenescimento para uma pele radiante.</p>
                    <div class="mt-4">
                        <img src="https://imgur.com/a/z7z3XZV" />
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Agendamento -->
    <section id="agendamento" class="py-16 px-4 bg-white">
        <div class="container mx-auto text-center">
            <h2 class="text-3xl font-bold text-gray-800 mb-6 dourado">Agende Seu Serviço</h2>
            <p class="text-lg text-gray-700 mb-8 max-w-xl mx-auto">
                Para garantir seu horário e desfrutar dos nossos serviços premium, agende seu atendimento pelo link abaixo:
            </p>
            <a href="https://www.trinks.com/viphairjp-" target="_blank" rel="noopener noreferrer" 
               class="inline-block bg-dourado text-black px-8 py-4 rounded-full text-lg font-bold hover:bg-yellow-400 transition duration-300">
                Agendar Agora
            </a>
        </div>
    </section>

    <!-- Galeria -->
    <section id="galeria" class="py-16 px-4">
        <div class="container mx-auto text-center">
            <h2 class="text-3xl font-bold text-gray-800 mb-6 dourado">Galeria de Transformações</h2>
            <div class="grid md:grid-cols-3 gap-4" id="gallery-grid">
                <img src="https://imgur.com/a/z7z3XZV" />
                <img src="https://imgur.com/a/z7z3XZV" />
                <img src="https://imgur.com/a/z7z3XZV" />
            </div>
        </div>
    </section>

    <!-- Depoimentos -->
    <section id="depoimentos" class="py-16 px-4 bg-dourado text-black">
        <div class="container mx-auto text-center">
            <h2 class="text-3xl font-bold mb-12">O que Nossos Clientes Dizem</h2>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="p-6 rounded-lg bg-white text-gray-700 fade-in">
                    <p class="mb-4">"Incrível experiência! Me senti como uma rainha. Recomendo!"</p>
                    <cite>- Ana Silva</cite>
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/2a07cba9-456e-4378-a5d9-39f02934e9f6.png" alt="Portrait of satisfied client Ana Silva with radiant skin and elegant hairstyle after treatments at Luxe Elegance salon" class="w-16 h-16 rounded-full mx-auto mt-4" />
                </div>
                <div class="p-6 rounded-lg bg-white text-gray-700 fade-in">
                    <p class="mb-4">"Serviços de alta qualidade e tratamento personalizado."</p>
                    <cite>- Carla Mendes</cite>
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/c1f9a342-f5b0-45cf-8005-e6d79716f82c.png" alt="Happy client Carla Mendes smiling with perfectly styled nails and luxurious makeup in beige salon backdrop" class="w-16 h-16 rounded-full mx-auto mt-4" />
                </div>
                <div class="p-6 rounded-lg bg-white text-gray-700 fade-in">
                    <p class="mb-4">"Ambiente luxuoso e profissionais excepcionais."</p>
                    <cite>- João Pereira</cite>
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/0b9f8ca1-4558-4853-abbf-8d3c4d56b76d.png" alt="Before and after comparison of client João Pereira with transformed appearance featuring gold accents in the salon's luxurious setting" class="w-16 h-16 rounded-full mx-auto mt-4" />
                </div>
            </div>
        </div>
    </section>

    <!-- Contato -->
    <section id="contato" class="py-16 px-4">
        <div class="container mx-auto text-center">
            <h2 class="text-3xl font-bold text-gray-800 mb-6 dourado">Entre em Contato</h2>
            <p class="text-lg text-gray-700 mb-8">Pronto para brilhar? Agende sua consulta hoje!</p>
            <form class="max-w-lg mx-auto bg-white p-8 rounded-lg shadow-lg">
                <div class="mb-4">
                    <input type="text" placeholder="Nome" class="w-full p-3 border rounded" required />
                </div>
                <div class="mb-4">
                    <input type="email" placeholder="E-mail" class="w-full p-3 border rounded" required />
                </div>
                <div class="mb-4">
                    <textarea placeholder="Mensagem" class="w-full p-3 border rounded" rows="4"></textarea>
                </div>
                <button type="submit" class="w-full bg-dourado text-black py-3 rounded font-bold hover:bg-yellow-400 transition">Enviar</button>
            </form>
            <div class="mt-8">
                <p><strong>Telefone:</strong> (21) 98686-8654</p>
                <p><strong>Endereço:</strong> Avenida Governador Antônio da Silva Mariz, 309 - Portal do Sol - Joao Pessoa - PB</p>
                <p><strong>E-mail:</strong> clemilson.paiva@gmail.com</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="dourado-bg text-center py-4 text-black">
        <p>© 2023 Vip Hair. Todos os direitos reservados.</p>
        <div class="flex justify-center space-x-4 mt-2">
            <a href="#" class="hover:text-white" aria-label="Facebook"><i class="fab fa-facebook text-xl"></i></a>
            <a href="#" class="hover:text-white" aria
