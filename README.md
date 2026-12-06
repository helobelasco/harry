# harry
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Harry Potter - Personagens</title>
    <style>
        body { font-family: Arial, sans-serif; background: #1a1a1a; color: #f0f0f0; text-align: center; }
        .card { background: #2a2a2a; border-radius: 8px; display: inline-block; width: 220px; margin: 10px; padding: 15px; vertical-align: top; }
        img { width: 100px; height: 140px; object-fit: cover; border-radius: 4px; }
    </style>
</head>
<body>
    <h1>Personagens de Harry Potter</h1>
    <div id="lista"></div>

    <script>
        async function carregarHarryPotter() {
        
            const resposta = await fetch('https://hp-api.onrender.com/api/characters');
            const dados = await resposta.json();
            const lista = document.getElementById('lista');
            

            dados.slice(0, 10).forEach(personagem => {
                const imagem = personagem.image || 'https://via.placeholder.com/100x140?text=Sem+Foto';
                lista.innerHTML += `
                    <div class="card">
                        <img src="${imagem}" alt="${personagem.name}">
                        <h3>${personagem.name}</h3>
                        <p>Casa: ${personagem.house || 'Harry'}</p>
                    </div>
                `;
            });
        }
        carregarHarryPotter();
    </script>
</body>
</html>
