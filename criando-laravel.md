### Requisitos
> * php +8.2
```
https://github.com/leokhoa/laragon/releases/download/8.6.1/laragon-wamp.exe
```
> * laravel global instalação
```
composer global require laravel/installer
```
> * composer
```
https://getcomposer.org/Composer-Setup.exe
```

### Testando ambiente
> * teste php
```
php -v
```
> * teste composer
```
composer -v
```

### Criando aplicação Laravel API
> * Laravel global
```
laravel new projeto-teste
```

> * Laravel Composer
```
composer create-project laravel/laravel projeto-teste
```

### 1. Selecione Kit would you like to Install
> * nome
> * Pest

### Pest vs PHP Unit
PHPUnit -> ( O Clássico ) 
* Exemplo
```
class ExemploTest extends TestCase {
    public function test_soma() {
        $this->assertEquals(2, 1 + 1);
    }
}
```
Pest ----> ( O Moderno )
* Exemplo
```
test('soma', function () {
    expect(1 + 1)->toBe(2);
});
```
> * Entrar na pasta do projeto
```
cd projeto-teste
```

### Diretório Laravel
> 1. app/ (O Coração do Sistema)
É aqui que você vai passar 80% do seu tempo. Essa pasta guarda toda a lógica da sua aplicação.

Models: Os arquivos que conversam com as tabelas do seu banco de dados.

Http/Controllers: Os arquivos que recebem o pedido do usuário, processam a lógica e devolvem uma resposta.

Http/Middleware: Os "seguranças" da sua aplicação (ex: verificam se o usuário está logado antes de deixar ele acessar uma página).

> 2. bootstrap/ (O Motor de Arranque)
Não confunda com o framework de CSS (o Twitter Bootstrap). Essa pasta guarda os arquivos que o Laravel usa para "ligar" o sistema toda vez que alguém acessa o seu site, além de guardar arquivos de cache para deixar a inicialização mais rápida. Você quase nunca vai precisar mexer aqui.

> 3. config/ (O Painel de Controle)
Como o nome diz, guarda todos os arquivos de configuração. Quer mudar o fuso horário do site? Configurar a senha do banco de dados? Alterar as credenciais de envio de e-mail? Tudo fica em arquivos simples de texto dentro desta pasta.

> 4. database/ (A Planta do Banco de Dados)
O Laravel não quer que você crie tabelas abrindo o MySQL manualmente. Você faz tudo por aqui:

Migrations: Arquivos de texto com as instruções para criar, alterar ou deletar as tabelas do seu banco.

Seeders e Factories: Arquivos usados para encher o seu banco de dados com informações falsas (para você testar o site sem precisar ficar digitando "Teste 1", "Teste 2").

> 5. public/ (A Vitrine)
Esta é a única pasta que fica exposta para a internet.

É aqui que fica o arquivo index.php (a porta de entrada de todo o sistema).

É aqui que você deve colocar as imagens, ícones e os arquivos CSS e JavaScript já prontos e compilados para o navegador do usuário baixar.

> 6. resources/ (A Fábrica de Telas)
Aqui ficam os materiais "brutos" antes de irem para a vitrine.

views/: É onde você cria as telas do seu site usando o motor de templates do Laravel (o famoso Blade), misturando HTML com PHP.

css/ e js/: Seus estilos e scripts antes de serem compilados (se você usar Tailwind ou Vue/React, por exemplo).

> 7. routes/ (O Mapa de URLs)
Sempre que alguém digita um endereço no seu site (ex: seusite.com/produtos), o Laravel olha para esta pasta para saber o que fazer.

web.php: Para as rotas do seu site tradicional (que devolvem telas HTML).

api.php: Para as rotas da sua API (que devolvem JSON, caso você vá conectar com um app de celular ou Next.js).

console.php: Para criar comandos personalizados para rodar no terminal.

> 8. storage/ (O Depósito)
Esta pasta guarda tudo o que é gerado depois que o site está no ar.

app/public/: Onde ficam salvos os arquivos que os seus usuários fazem upload (como fotos de perfil).

logs/: Se o seu site der um erro, é no arquivo laravel.log que o erro ficará gravado para você ler depois.

framework/: Arquivos temporários de sessão e cache (não precisa mexer).

> 9. tests/ (O Laboratório)
Onde você escreve códigos (usando PHPUnit ou Pest) que testam o seu próprio código. Serve para garantir que uma atualização nova não quebrou algo que já estava funcionando.

> 10. vendor/ (A Caixa de Ferramentas)
Lembra do Composer? Todos os pacotes e bibliotecas que ele baixa (incluindo o próprio código-fonte do Laravel) ficam guardados aqui. Regra de ouro: nunca edite nenhum arquivo dentro da pasta vendor, pois se você atualizar o sistema, o Composer vai apagar suas alterações.