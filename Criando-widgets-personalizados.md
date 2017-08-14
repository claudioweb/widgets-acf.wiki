### Personalize um widget

Siga o tutorial a seguir para criar e personalizar seu widget:

1. Acesse a pasta do plugin em **wp-content/plugins/widgets-acf**
2. Copie a pasta **widgets-templates**
3. Cole a pasta **widgets-templates** dentro do seu tema ao lado da index.php **/wp-content/themes/tema**
4. Pronto, agora você ja pode editar e criar widgets para seu tema.

### Como criar um widget
Como pode observar em um dos widgets, para definir os campos que serão utilizados basta utilizar os seguintes parametros:

$fields['icon'] = 'icone em font awesome';
$fields['text__']['label] = 'Nome do campo';

em breve mais opções...