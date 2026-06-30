# curr-culo
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Currículo - João Alberto</title>

<style>
body{
    background-color:#f4f4f4;
}

header{
    background-color:#0d6efd;
    color:white;
    padding:60px 20px;
    text-align:center;
}

.card{
    transition:0.5s;
}

.card:hover{
    transform:translateY(-5px);
    box-shadow:0 8px 20px rgba(0,0,0,0.2);
}
</style>

</head>
<body>

<!-- Navbar Bootstrap -->

<header>
    <h1>João Alberto da Silva Borges</h1>
    <p>Estudante de Manutenção e Suporte em Informática</p>
</header>

<div class="container my-5">

    <div class="row g-4">

        <!-- Card Bootstrap -->
        <div class="col-md-6">
            <div class="card h-100" id="sobre">
                <div class="card-body">
                    <h3 class="card-title">Sobre Mim</h3>

                    <p>
                        Meu nome é João Alberto da Silva Borges,
                        sou estudante do curso de Manutenção e
                        Suporte em Informática.
                      </p>

                    <p>
                        Tenho interesse por tecnologia,
                        computadores e desenvolvimento web.
                    </p>

                    <p>
                        Meu objetivo é concluir o curso e iniciar
                        minha atuação profissional na área.
                    </p>
                </div>
            </div>
        </div>

        <!-- Card Bootstrap -->
        <div class="col-md-6">
            <div class="card h-100" id="habilidades">
                <div class="card-body">
                    <h3 class="card-title">Habilidades</h3>

                    <ul>
                        <li>Informática Básica</li>
                        <li>HTML Básico</li>
                        <li>CSS Básico</li>
                        <li>Manutenção de Computadores</li>
                    </ul>

                    
                    
                </div>
            </div>
        </div>

        <div class="col-12">
            <div class="card" id="redes">
                <div class="card-body">
                    <h3 class="card-title">Rede Social</h3>

                  <p>nenhuma</p>
                    
                </div>
            </div>
        </div>

    </div>

</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
