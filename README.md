Preparação do ambiente
- Criar um ambiente virtual para excutar o pipeline: python -m venv venv ou python3 -m venv venv
- Instalar dependências: pip install -r requirements.txt
- 

Etapa 1 — Limpeza e Tratamento de Texto

Durante a exploração inicial do texto foram encontradas tags e entidades html, caracteres de controle e url's.
Para lidar com esses achado utilizei:
- html.unescape para decodificar as entidades html;
- BeautifulSoup para remover as tags html;
- Normalização dos caracteres utilizando NFKC;
- Remoção de URL's, caracteres de controle e normalização de espaços com Regex.



https://docs.python.org/pt-br/3/library/re.html
