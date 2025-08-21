# Esse repositório descreve 3 ténicas dentro de POO

# Herança

- Quando falamos de herança, e em específico nesse cenário onde tentamos aplicar comportamentos em comum aos animais, ao criar uma classe Animal que tem X comportamentos, isso nos atende até um certo ponto, e esse é o problema da Herança, ela tem um limite pois quando o sistema abranger outros tipos de animais, alguns metódos já não seriam viáveis e a inclusão deles gerariam problemas como repetição de código ou dificuldade para implementar novas funcionalidades. Sendo assim ela seria muito melhor aplicada em cenários onde você só poderia ter dois tipos de classes herdadas ex:( Pessoa -> Pessoa física/Pessoa jurídica.

# Composição / Associação

- Na composição/associação, já temos uma flexibilidade maior pois ambas tem regras similares porém distinguem no geral, mas a finalidade é a mesma. Nesse cenário, criamos classes que vão representar os comportamentos, e ao criar a Classe do animal, utilizamos um metódo construtor para instanciar os comportamentos que são compatíveis com as suas características, o que pode tornar o código um pouco mais complexo, mas está aberto para implementações e escalabilidade já que torna o código mais flexível e menos acoplado.

# Injeção de Dependencia

- Na composição/associação ainda temos um certo nível de acomplamento no código, a injeção de dependências, traz um princípio de desacoplamento entre as classes, sendo assim, uma classe deve receber suas dependências (classes necessárias para seu funcionamento) de fontes externas, contrário a composição que usa um objeto para montar o outro (ACOPLAMENTO); Para além do código que produzimos em aula, temos um ponto bem importante a respeito das injeções de dependências, esse padrão nos permite fazer com que classes não dependam da injeção de classes e sim de interfaces ou classes abstratas, o que facilita a substituição e manutenção do código.
