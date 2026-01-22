# Aula 01: Shell e Ambiente de Usuário

## 📋 Objetivos da Aula

Ao final desta aula, você será capaz de:
- Entender o que é um shell e sua importância
- Trabalhar com variáveis de ambiente
- Utilizar expansões e redirecionamentos eficientemente
- Manipular o sistema via CLI com fluidez usando comandos fundamentais

## 📁 Estrutura de Prática

Esta aula inclui uma estrutura de pastas organizada para prática em `pratica/`:

- `01-variaveis/` - Arquivos para praticar variáveis de ambiente
- `02-expansoes/` - Arquivos para praticar glob, brace e command substitution
- `03-redirecionamento/` - Arquivos para praticar redirecionamento
- `04-pipes/` - Arquivos para praticar pipes e pipelines
- `05-navegacao/` - Estrutura de diretórios para navegação
- `06-arquivos/` - Arquivos para copiar, mover e remover
- `07-visualizacao/` - Arquivos de diferentes tamanhos para cat, less, head, tail
- `08-busca/` - Arquivos e logs para praticar grep e find
- `09-texto/` - Arquivos de dados para processamento com sed, awk, cut, sort

---

## 1. Shell (Bash/Zsh)

### O que é um Shell?

O **shell** é um interpretador de comandos que atua como interface entre você e o sistema operacional Linux/Unix. É o programa que processa seus comandos e os executa no sistema.

**Principais shells:**
- **Bash** (Bourne Again Shell): padrão na maioria das distribuições Linux
- **Zsh** (Z Shell): popularizado pelo Oh My Zsh, mais recursos e melhorias

O shell permite:
- Executar programas
- Gerenciar arquivos e diretórios
- Controlar processos
- Automatizar tarefas
- Criar scripts

---

## 2. Variáveis de Ambiente

Variáveis de ambiente são valores armazenados que podem ser acessados por programas e scripts durante a execução.

### Visualizando Variáveis

```bash
# Ver todas as variáveis
env

# Ver uma variável específica
echo $HOME
echo $USER
echo $PATH
```

### Definindo Variáveis

```bash
# Variável temporária (apenas na sessão atual)
export NOME="João"
echo $NOME

# Variável local (apenas no script/sessão)
MINHA_VAR="valor"
echo $MINHA_VAR
```

### Variáveis Importantes

- `$HOME`: Diretório home do usuário
- `$USER`: Nome do usuário atual
- `$PATH`: Lista de diretórios onde o shell procura executáveis
- `$PWD`: Diretório atual (Present Working Directory)
- `$SHELL`: Caminho do shell atual

### Exemplos Práticos

```bash
# Verificar seu diretório home
echo "Meu diretório home é: $HOME"

# Verificar o shell atual
echo "Estou usando: $SHELL"

# Verificar o PATH
echo $PATH | tr ':' '\n'  # Mostra cada diretório em uma linha

# Usar variáveis em caminhos
cd $HOME/Documents
ls $HOME/Downloads

# Variáveis em scripts
PROJETO="MeuProjeto"
VERSÃO="1.0.0"
echo "Projeto: $PROJETO versão $VERSÃO"

# Variáveis com valores padrão
echo ${VARIAVEL:-"valor padrão"}  # Usa valor padrão se variável não existir
echo ${VARIAVEL:="valor padrão"}   # Define e usa valor padrão

# Verificar se variável está definida
[ -z "$VARIAVEL" ] && echo "Variável vazia ou não definida"

# Combinar variáveis
NOME="João"
SOBRENOME="Silva"
NOME_COMPLETO="$NOME $SOBRENOME"
echo $NOME_COMPLETO
```

### Prática com Arquivos

Use os arquivos em `pratica/01-variaveis/` para praticar:
- `config.txt` - Arquivo de configuração
- `script.sh` - Script de exemplo

---

## 3. Expansões

As expansões permitem que o shell transforme determinadas sequências de caracteres antes de executar o comando.

### 3.1 Glob (*)

O asterisco `*` corresponde a qualquer sequência de caracteres (exceto `/`).

```bash
# Listar todos os arquivos .txt
ls *.txt

# Listar todos os arquivos que começam com "doc"
ls doc*

# Listar todos os arquivos que terminam com ".log"
ls *.log

# Combinar padrões
ls doc*.txt

# Outros padrões glob
ls arquivo?.txt          # ? corresponde a um único caractere
ls arquivo[0-9].txt      # [0-9] corresponde a um dígito
ls arquivo[abc].txt      # [abc] corresponde a a, b ou c
ls arquivo[!0-9].txt     # [!0-9] corresponde a qualquer coisa exceto dígitos

# Buscar em subdiretórios (com find)
find . -name "*.txt"
find . -name "arquivo*" -type f

# Exemplos práticos
ls *.log *.txt           # Múltiplos padrões
ls arquivo{1..10}.txt    # Combinando glob com brace expansion
```

### Prática com Arquivos

Use os arquivos em `pratica/02-expansoes/` para praticar:
- `arquivo1.txt`, `arquivo2.txt`, `arquivo3.txt` - Para glob
- `doc1.txt`, `doc2.txt` - Para padrões específicos
- `app.log` - Para arquivos de log

### 3.2 Brace ({})

Permite gerar múltiplas strings ou sequências.

```bash
# Criar múltiplos arquivos de uma vez
touch arquivo{1,2,3}.txt
# Resultado: arquivo1.txt, arquivo2.txt, arquivo3.txt

# Com intervalos
touch arquivo{1..5}.txt
# Resultado: arquivo1.txt até arquivo5.txt

# Sequências de letras
mkdir pasta{A..D}
# Resulta em: pastaA, pastaB, pastaC, pastaD

# Combinar
mkdir projeto{1..3}-{backup,original}
# Cria: projeto1-backup, projeto1-original, projeto2-backup, etc.

# Mais exemplos
touch backup-{2020..2024}-{01..12}.txt  # Anos e meses
mkdir -p src/{main,test}/{java,resources}  # Estrutura de projeto
echo arquivo{1..10}{a..c}.txt  # Combinações múltiplas

# Com zeros à esquerda
touch arquivo{001..100}.txt  # arquivo001.txt até arquivo100.txt

# Sequências reversas
touch arquivo{10..1}.txt  # De 10 até 1

# Com strings
echo {antes,depois}-processamento
# Resultado: antes-processamento depois-processamento
```

### 3.3 Command Substitution

Permite usar a saída de um comando como parte de outro comando.

**Sintaxe:**
- `$(comando)` - Forma moderna (recomendada)
- `` `comando` `` - Forma antiga (backticks)

```bash
# Usar data no nome de um arquivo
touch backup-$(date +%Y%m%d).tar.gz

# Contar arquivos em um diretório
echo "Existem $(ls | wc -l) arquivos aqui"

# Verificar tamanho do diretório atual
echo "Tamanho: $(du -sh . | cut -f1)"

# Armazenar em variável
ARQUIVOS=$(ls *.txt)
echo "Arquivos .txt: $ARQUIVOS"

# Mais exemplos práticos
HOSTNAME=$(hostname)
echo "Conectado em: $HOSTNAME"

# Aninhamento (substituição dentro de substituição)
echo "Hoje é $(date +%A), dia $(date +%d) de $(date +%B)"

# Em loops
for arquivo in $(ls *.txt); do
    echo "Processando: $arquivo"
done

# Com pipes
LINHAS=$(cat arquivo.txt | wc -l)
echo "Total de linhas: $LINHAS"

# Comparações
if [ $(whoami) = "root" ]; then
    echo "Executando como root!"
fi

# Em caminhos
cd $(dirname $(which python))
```

---

## 4. Redirecionamento

O redirecionamento permite controlar de onde os comandos leem entrada e para onde enviam saída.

### 4.1 Redirecionamento de Saída

#### `>` (sobrescrever)

```bash
# Salvar saída em arquivo (sobrescreve se existir)
ls > lista_arquivos.txt

# Verificar conteúdo
cat lista_arquivos.txt
```

#### `>>` (anexar)

```bash
# Adicionar ao final do arquivo (não sobrescreve)
echo "Nova linha" >> arquivo.txt
echo "Mais uma linha" >> arquivo.txt
```

### 4.2 Redirecionamento de Entrada

#### `<` (ler de arquivo)

```bash
# Contar linhas de um arquivo
wc -l < arquivo.txt

# Ordenar conteúdo de um arquivo
sort < dados.txt
```

### 4.3 Redirecionamento de Erros

#### `2>` (redirecionar erros)

```bash
# Salvar apenas erros em arquivo
ls arquivo_inexistente 2> erros.txt

# Descartar erros
rm arquivo_inexistente 2> /dev/null
```

#### `&>` (saída e erros juntos)

```bash
# Redirecionar saída normal e erros para o mesmo arquivo
comando &> saida_completa.txt

# Ou de forma explícita
comando > saida.txt 2>&1
```

### Exemplos Práticos Avançados

```bash
# Salvar lista de arquivos e erros separadamente
ls -la > sucesso.txt 2> erros.txt

# Log completo (sucesso + erros)
comando &> log.txt

# Descartar saída, manter apenas erros visíveis
comando > /dev/null

# Descartar tudo (silenciar comando)
comando > /dev/null 2>&1

# Redirecionar stdout e stderr para lugares diferentes
comando > saida.txt 2> erros.txt

# Anexar stdout e stderr
comando >> log.txt 2>&1

# Usar tee para ver e salvar simultaneamente
ls -la | tee lista.txt
ls -la | tee -a lista.txt  # Anexar ao arquivo

# Redirecionar para múltiplos destinos
ls -la | tee arquivo1.txt arquivo2.txt

# Redirecionar entrada de múltiplos arquivos
cat arquivo1.txt arquivo2.txt > combinado.txt

# Redirecionamento aqui-document
cat > script.sh << EOF
#!/bin/bash
echo "Script gerado automaticamente"
EOF
```

### Prática com Arquivos

Use os arquivos em `pratica/03-redirecionamento/` para praticar:
- `dados-originais.txt` - Para redirecionamento de entrada
- Teste redirecionamento de erros tentando acessar arquivos inexistentes

---

## 5. Pipes (|)

Pipes permitem conectar a saída de um comando à entrada de outro, criando pipelines poderosos.

### Conceito

```
comando1 | comando2 | comando3
```

A saída de `comando1` vai para a entrada de `comando2`, e assim por diante.

### Exemplos Práticos

```bash
# Contar arquivos em um diretório
ls | wc -l

# Pesquisar em arquivos e contar resultados
grep "erro" *.log | wc -l

# Filtrar e ordenar processos
ps aux | grep python | sort

# Encontrar arquivos grandes
find . -type f | xargs du -h | sort -rh | head -10

# Ver apenas as últimas linhas de um log filtrado
tail -f /var/log/syslog | grep "error"

# Estatísticas de arquivos
ls -la | awk '{print $9, $5}' | sort -k2 -n

# Mais exemplos úteis
# Filtrar, ordenar e mostrar top 5
cat arquivo.txt | grep "padrão" | sort | head -5

# Processar e contar
cat log.txt | grep ERROR | wc -l

# Pipeline com múltiplas transformações
cat dados.txt | cut -d: -f1 | sort | uniq | wc -l

# Combinar find, grep e sort
find . -name "*.txt" | xargs grep "palavra" | sort -u

# Processar e salvar
ls -la | grep "\.txt$" | awk '{print $9}' | sort > arquivos_ordenados.txt

# Pipeline com tee (ver e salvar)
ps aux | grep python | tee processos.txt | wc -l

# Filtrar linhas vazias
cat arquivo.txt | grep -v "^$" | wc -l

# Extrair e processar
cat log.txt | grep "ERROR" | cut -d' ' -f1 | sort | uniq -c
```

### Prática com Arquivos

Use os arquivos em `pratica/04-pipes/` para praticar:
- `lista-nomes.txt` - Para ordenação e filtragem
- `numeros.txt` - Para processamento numérico

---

## 6. Comandos Fundamentais

> **Importante**: Entenda o que cada comando faz e quando usá-lo. Não decore tudo de uma vez!

### 6.1 Navegação

#### `ls` - Listar arquivos e diretórios

```bash
ls                    # Lista simples
ls -l                 # Lista detalhada (long format)
ls -a                 # Inclui arquivos ocultos (all)
ls -lh                # Tamanhos legíveis (human-readable)
ls -lt                # Ordenado por data (mais recente primeiro)
ls -R                 # Recursivo (mostra subdiretórios)
ls *.txt              # Apenas arquivos .txt

# Mais opções úteis
ls -la                # Lista tudo incluindo ocultos, formato longo
ls -lS                # Ordenado por tamanho (maior primeiro)
ls -ltr               # Ordenado por data reversa (mais antigo primeiro)
ls -lhS               # Tamanhos legíveis, ordenado por tamanho
ls -d */              # Apenas diretórios
ls -1                 # Um arquivo por linha
ls --color=auto        # Cores (auto-detecta terminal)
ls -F                 # Adiciona indicadores (/ para dir, * para executável)
ls -X                 # Ordenado por extensão
ls -t                 # Ordenado por tempo de modificação
ls -u                 # Ordenado por tempo de acesso
ls -r                 # Ordenação reversa
ls -R | grep "\.txt$" # Buscar recursivamente arquivos .txt
```

### Prática com Arquivos

Use os arquivos em `pratica/05-navegacao/` para praticar:
- `subdir1/`, `subdir2/` - Para navegação recursiva
- `.arquivo-oculto` - Para testar `ls -a`

#### `cd` - Mudar diretório

```bash
cd                    # Vai para o diretório home
cd ~                  # Vai para o diretório home
cd ..                 # Vai para o diretório pai
cd -                  # Volta para o diretório anterior
cd /caminho/completo  # Caminho absoluto
cd caminho/relativo   # Caminho relativo

# Mais exemplos
cd ~/Documents        # Vai para Documents no home
cd ../..              # Sobe dois níveis
cd $HOME              # Usa variável de ambiente
cd $(pwd)/subdir      # Combina com command substitution
cd -P                 # Resolve links simbólicos (physical)
cd -L                 # Segue links simbólicos (logical, padrão)

# Dicas
# Use TAB para autocompletar
# Use cd sem argumentos para voltar ao home
# cd - alterna entre dois diretórios
```

#### `pwd` - Mostrar diretório atual

```bash
pwd                   # Print Working Directory
```

### 6.2 Arquivos

#### `cp` - Copiar

```bash
cp arquivo.txt copia.txt                    # Copiar arquivo
cp -r diretorio/ backup/                    # Copiar diretório (-r = recursivo)
cp -v arquivo*.txt destino/                 # Verboso (-v mostra o que está copiando)
cp -p arquivo.txt backup/                   # Preserva permissões e timestamps (-p)

# Mais opções úteis
cp -i arquivo.txt destino/                  # Interativo (pergunta antes de sobrescrever)
cp -u arquivo.txt destino/                  # Atualiza apenas se origem for mais recente
cp -n arquivo.txt destino/                  # Não sobrescreve arquivos existentes
cp -a diretorio/ backup/                    # Modo arquivo (preserva tudo: -pdr)
cp -R diretorio/ backup/                    # Recursivo (alternativa a -r)
cp arquivo1.txt arquivo2.txt destino/       # Copiar múltiplos arquivos
cp -t destino/ arquivo1.txt arquivo2.txt    # Especificar destino primeiro
cp -l arquivo.txt link.txt                  # Criar hard link em vez de copiar
cp -s arquivo.txt link.txt                  # Criar symbolic link em vez de copiar
cp --backup=numbered arquivo.txt            # Backup numerado se arquivo existir
cp -b arquivo.txt                          # Backup simples (adiciona ~)
```

### Prática com Arquivos

Use os arquivos em `pratica/06-arquivos/` para praticar:
- `origem.txt` - Para copiar
- `para-renomear.txt` - Para renomear com mv
- `para-remover.txt` - Para remover

#### `mv` - Mover/Renomear

```bash
mv arquivo.txt novo_nome.txt                # Renomear
mv arquivo.txt diretorio/                   # Mover para diretório
mv arquivo1.txt arquivo2.txt pasta/         # Mover múltiplos

# Mais opções úteis
mv -i arquivo.txt destino/                  # Interativo (pergunta antes de sobrescrever)
mv -v arquivo.txt destino/                  # Verboso (mostra o que está movendo)
mv -u arquivo.txt destino/                  # Move apenas se origem for mais recente
mv -n arquivo.txt destino/                  # Não sobrescreve arquivos existentes
mv -b arquivo.txt                          # Backup antes de sobrescrever
mv --backup=numbered arquivo.txt            # Backup numerado
mv arquivo*.txt destino/                    # Mover múltiplos com glob
mv -t destino/ arquivo1.txt arquivo2.txt   # Especificar destino primeiro
```

**Nota**: `mv` também pode renomear diretórios.

#### `rm` - Remover

```bash
rm arquivo.txt                              # Remover arquivo
rm -r diretorio/                            # Remover diretório recursivamente
rm -f arquivo.txt                           # Forçar remoção (-f = force)
rm -i arquivo.txt                           # Modo interativo (pergunta antes)
rm -rf diretorio/                           # ⚠️ CUIDADO: Remove tudo sem perguntar
```

**⚠️ ATENÇÃO**: `rm -rf` é muito perigoso! Use com extremo cuidado.

#### `ln` - Criar links

```bash
# Link simbólico (soft link)
ln -s arquivo_original.txt link.txt

# Link físico (hard link)
ln arquivo_original.txt link.txt

# Diferença:
# - Soft link: aponta para o nome do arquivo (pode quebrar se original for removido)
# - Hard link: aponta para o mesmo inode (mesmo arquivo físico, não quebra)

# Mais exemplos
ln -s /caminho/absoluto/arquivo.txt link.txt  # Link simbólico com caminho absoluto
ln -s ../arquivo.txt link.txt                  # Link simbólico com caminho relativo
ln -sf arquivo.txt link.txt                    # Forçar (-f) sobrescrever link existente
ln -sv arquivo.txt link.txt                    # Verboso (-v) mostra o que está criando
ln arquivo1.txt arquivo2.txt                   # Criar hard link (arquivo2 aponta para arquivo1)

# Links para diretórios
ln -s diretorio/ link_para_dir                # Link simbólico para diretório
# Nota: Hard links não funcionam para diretórios
```

### 6.3 Visualização

#### `cat` - Mostrar arquivo completo

```bash
cat arquivo.txt                             # Mostra todo o conteúdo
cat arquivo1.txt arquivo2.txt               # Concatena arquivos
cat -n arquivo.txt                          # Com numeração de linhas

# Mais opções úteis
cat -b arquivo.txt                          # Numera apenas linhas não vazias
cat -s arquivo.txt                          # Suprime linhas vazias múltiplas
cat -E arquivo.txt                          # Mostra $ no final de cada linha
cat -T arquivo.txt                          # Mostra TABs como ^I
cat -A arquivo.txt                          # Mostra todos os caracteres especiais (-vET)
cat -v arquivo.txt                          # Mostra caracteres não imprimíveis
cat arquivo1.txt arquivo2.txt > combinado.txt  # Concatena e salva
cat >> arquivo.txt                          # Anexa entrada do teclado (Ctrl+D para sair)
cat < arquivo.txt                           # Redirecionamento de entrada
```

### Prática com Arquivos

Use os arquivos em `pratica/07-visualizacao/` para praticar:
- `arquivo-pequeno.txt` - Para praticar `cat`
- `arquivo-medio.txt` - Para praticar `less`
- `arquivo-grande.txt` - Para praticar `head` e `tail`

#### `less` - Visualizar página por página

```bash
less arquivo.txt                            # Abre visualizador interativo

# Comandos dentro do less:
# Navegação:
#   Espaço ou f: próxima página
#   b: página anterior
#   Enter ou e: próxima linha
#   y: linha anterior
#   g: ir para início do arquivo
#   G: ir para fim do arquivo
#   {número}G: ir para linha específica (ex: 50G)
#   Ctrl+F: próxima página
#   Ctrl+B: página anterior

# Busca:
#   /texto: buscar para frente
#   ?texto: buscar para trás
#   n: próximo resultado
#   N: resultado anterior
#   /^texto: buscar no início da linha
#   /texto$: buscar no fim da linha

# Outros:
#   q: sair
#   h: ajuda
#   =: mostrar informações do arquivo (linha atual, total, etc)
#   v: abrir no editor (padrão vi)
#   s: salvar conteúdo atual em arquivo
#   |: pipe linha atual para comando externo

# Opções na linha de comando:
less -N arquivo.txt                         # Mostra números de linha
less -S arquivo.txt                         # Não quebra linhas longas
less -i arquivo.txt                         # Busca case-insensitive
less -F arquivo.txt                         # Sai automaticamente se arquivo cabe em uma tela
less +50 arquivo.txt                        # Começa na linha 50
less +/palavra arquivo.txt                  # Começa na primeira ocorrência de "palavra"
```

#### `head` - Primeiras linhas

```bash
head arquivo.txt                            # Primeiras 10 linhas
head -n 20 arquivo.txt                      # Primeiras 20 linhas
head -c 100 arquivo.txt                     # Primeiros 100 bytes

# Mais exemplos
head -n 5 arquivo.txt                       # Primeiras 5 linhas
head -20 arquivo.txt                        # Forma abreviada (sem -n)
head -c 1K arquivo.txt                      # Primeiros 1KB (K, M, G suportados)
head -q arquivo1.txt arquivo2.txt           # Suprime cabeçalhos de arquivo
head -v arquivo.txt                         # Sempre mostra cabeçalho de arquivo
head -n -5 arquivo.txt                      # Mostra tudo exceto as últimas 5 linhas
head arquivo1.txt arquivo2.txt              # Primeiras linhas de múltiplos arquivos
head -n 10 arquivo.txt | tail -n 5          # Linhas 6 a 10 (combina head e tail)
```

#### `tail` - Últimas linhas

```bash
tail arquivo.txt                            # Últimas 10 linhas
tail -n 20 arquivo.txt                      # Últimas 20 linhas
tail -f arquivo.log                         # Segue o arquivo em tempo real (follow)

# Mais exemplos
tail -n 5 arquivo.txt                       # Últimas 5 linhas
tail -20 arquivo.txt                        # Forma abreviada (sem -n)
tail -c 100 arquivo.txt                     # Últimos 100 bytes
tail -c 1K arquivo.txt                     # Últimos 1KB
tail -n +20 arquivo.txt                     # A partir da linha 20 até o fim
tail -f arquivo.log | grep ERROR           # Seguir e filtrar simultaneamente
tail -F arquivo.log                         # Follow com retry (útil para logs rotacionados)
tail -q arquivo1.txt arquivo2.txt           # Suprime cabeçalhos de arquivo
tail -v arquivo.txt                         # Sempre mostra cabeçalho de arquivo
tail -n +5 arquivo.txt | head -n 10         # Linhas 5 a 14 (combina tail e head)
```

### 6.4 Busca

#### `grep` - Buscar texto

```bash
grep "palavra" arquivo.txt                  # Buscar palavra
grep -i "palavra" arquivo.txt               # Case-insensitive
grep -r "palavra" diretorio/                # Busca recursiva
grep -n "palavra" arquivo.txt               # Mostra números das linhas
grep -v "palavra" arquivo.txt               # Inverte (linhas que NÃO contêm)
grep -E "padrão|outro" arquivo.txt          # Expressão regular estendida

# Mais opções úteis
grep -l "palavra" *.txt                     # Mostra apenas nomes dos arquivos com match
grep -L "palavra" *.txt                     # Mostra arquivos que NÃO contêm
grep -c "palavra" arquivo.txt               # Conta ocorrências por arquivo
grep -h "palavra" arquivo*.txt              # Suprime nomes de arquivo na saída
grep -H "palavra" arquivo.txt               # Sempre mostra nome do arquivo
grep -w "palavra" arquivo.txt               # Busca palavra completa (word)
grep -x "linha completa" arquivo.txt        # Linha que corresponde exatamente
grep -A 3 "palavra" arquivo.txt             # Mostra 3 linhas após o match
grep -B 3 "palavra" arquivo.txt             # Mostra 3 linhas antes do match
grep -C 3 "palavra" arquivo.txt             # Mostra 3 linhas antes e depois
grep --color=auto "palavra" arquivo.txt     # Destaca matches com cores
grep -f padroes.txt arquivo.txt             # Lê padrões de arquivo
grep -q "palavra" arquivo.txt               # Modo quiet (só código de saída)
grep "^palavra" arquivo.txt                 # Começa com "palavra"
grep "palavra$" arquivo.txt                 # Termina com "palavra"
grep -R --include="*.txt" "palavra" .       # Recursivo apenas em .txt
grep -R --exclude="*.log" "palavra" .       # Recursivo excluindo .log
```

### Prática com Arquivos

Use os arquivos em `pratica/08-busca/` para praticar:
- `texto1.txt`, `texto2.txt`, `texto3.txt` - Para busca básica
- `subdir/texto4.txt` - Para busca recursiva
- `app1.log`, `app2.log` - Para buscar em logs

#### `find` - Buscar arquivos

```bash
find . -name "*.txt"                        # Buscar arquivos .txt no diretório atual
find /home -name "arquivo.txt"              # Buscar em caminho específico
find . -type f -name "*.log"                # Apenas arquivos (-type f)
find . -type d -name "pasta*"               # Apenas diretórios (-type d)
find . -size +100M                          # Arquivos maiores que 100MB
find . -mtime -7                            # Modificados nos últimos 7 dias
find . -user joao                           # Arquivos do usuário joao
find . -perm 644                            # Com permissões específicas

# Mais opções úteis
find . -type f                              # Apenas arquivos regulares
find . -type d                              # Apenas diretórios
find . -type l                              # Apenas links simbólicos
find . -name "*.txt" -o -name "*.log"      # OR: .txt OU .log
find . -name "*.txt" -a -size +1M           # AND: .txt E maior que 1MB
find . -not -name "*.txt"                   # NOT: não .txt
find . -maxdepth 2 -name "*.txt"            # Limitar profundidade
find . -mindepth 2 -name "*.txt"            # Mínimo de profundidade
find . -size +10M -size -100M               # Entre 10MB e 100MB
find . -mtime -1                            # Modificados nas últimas 24h
find . -mtime +30                           # Modificados há mais de 30 dias
find . -atime -7                            # Acessados nos últimos 7 dias
find . -newer arquivo.txt                   # Mais recentes que arquivo.txt
find . -empty                               # Arquivos ou diretórios vazios
find . -executable                          # Arquivos executáveis
find . -readable                            # Arquivos legíveis
find . -writable                            # Arquivos graváveis
find . -name "*.txt" -delete                # Deletar arquivos encontrados
find . -name "*.txt" -exec rm {} \;         # Deletar (alternativa)
find . -name "*.txt" -print0 | xargs -0 rm  # Deletar (seguro para espaços)
find . -name "*.txt" -ls                    # Lista detalhada
find . -name "*.txt" -printf "%p %s\n"      # Formato customizado
find . -name "*.txt" -ok rm {} \;           # Interativo (pergunta antes)
```

#### `xargs` - Passar saída como argumentos

```bash
find . -name "*.txt" | xargs rm            # Remove todos os .txt encontrados
find . -name "*.log" | xargs grep "erro"   # Busca "erro" em todos os .log
echo arquivo1 arquivo2 | xargs cp -t backup/  # Copia múltiplos para backup

# Mais opções úteis
find . -name "*.txt" -print0 | xargs -0 rm    # Seguro para nomes com espaços (-0)
find . -name "*.txt" | xargs -I {} cp {} backup/  # Substituição com -I
find . -name "*.txt" | xargs -n 1 rm         # Processa um por vez (-n 1)
find . -name "*.txt" | xargs -P 4 grep "palavra"  # Paralelo (4 processos)
find . -name "*.txt" | xargs -t rm           # Verboso (mostra comandos)
find . -name "*.txt" | xargs -p rm            # Interativo (pergunta antes)
echo "1 2 3" | xargs -n 1 echo                # Processa um argumento por vez
echo "1 2 3" | xargs -n 2 echo               # Processa dois argumentos por vez
ls *.txt | xargs wc -l                       # Conta linhas de todos os .txt
find . -name "*.txt" | xargs -d '\n' wc -l   # Usa newline como delimitador
```

### 6.5 Texto

#### `sed` - Editor de stream

```bash
sed 's/velho/novo/g' arquivo.txt            # Substituir texto
sed -i 's/velho/novo/g' arquivo.txt         # Editar arquivo in-place
sed '2d' arquivo.txt                         # Deletar linha 2
sed '2,5d' arquivo.txt                       # Deletar linhas 2 a 5
sed -n '2,5p' arquivo.txt                   # Mostrar apenas linhas 2 a 5

# Mais exemplos úteis
sed 's/velho/novo/' arquivo.txt              # Substitui apenas primeira ocorrência por linha
sed 's/velho/novo/2' arquivo.txt             # Substitui segunda ocorrência
sed 's/velho/novo/g' arquivo.txt            # Substitui todas (global)
sed 's/^/# /' arquivo.txt                    # Adiciona # no início de cada linha
sed 's/$/;/' arquivo.txt                     # Adiciona ; no final de cada linha
sed '/padrão/d' arquivo.txt                  # Deleta linhas que contêm "padrão"
sed '/^$/d' arquivo.txt                      # Remove linhas vazias
sed '1,10d' arquivo.txt                      # Remove linhas 1 a 10
sed -n '10,20p' arquivo.txt                  # Mostra apenas linhas 10 a 20
sed 's/.*/\U&/' arquivo.txt                  # Converte para maiúsculas
sed 's/.*/\L&/' arquivo.txt                  # Converte para minúsculas
sed -i.bak 's/velho/novo/g' arquivo.txt     # Cria backup antes de editar
sed 's/[0-9]//g' arquivo.txt                # Remove todos os dígitos
sed 's/^[ \t]*//' arquivo.txt                # Remove espaços no início
sed 's/[ \t]*$//' arquivo.txt                # Remove espaços no final
sed '/^#/d' arquivo.txt                      # Remove linhas que começam com #
sed -e 's/foo/bar/' -e 's/baz/qux/' arquivo.txt  # Múltiplas substituições
```

### Prática com Arquivos

Use os arquivos em `pratica/09-texto/` para praticar:
- `texto-para-sed.txt` - Para substituições
- `notas.txt` - Para processamento com awk e cut
- `usuarios.txt` - Para processar dados delimitados
- `dados.csv` - Para processar CSV
- `lista-duplicada.txt` - Para ordenação e remoção de duplicatas

#### `awk` - Processamento de texto avançado

```bash
awk '{print $1}' arquivo.txt                # Imprime primeira coluna
awk '{print $1, $3}' arquivo.txt            # Imprime colunas 1 e 3
awk -F: '{print $1}' /etc/passwd            # Usa : como separador
awk '$2 > 100 {print $1}' arquivo.txt       # Condicional
awk '{sum += $1} END {print sum}' arquivo.txt  # Soma coluna 1

# Mais exemplos úteis
awk '{print NR, $0}' arquivo.txt            # Adiciona número de linha
awk '{print NF}' arquivo.txt                # Número de campos por linha
awk '{print $NF}' arquivo.txt               # Último campo
awk 'NF > 0' arquivo.txt                    # Remove linhas vazias
awk '/padrão/' arquivo.txt                  # Linhas que contêm "padrão"
awk '/^[0-9]/' arquivo.txt                  # Linhas que começam com dígito
awk '$2 > 50 && $2 < 100' arquivo.txt       # Condições múltiplas
awk '{sum += $2; count++} END {print sum/count}' arquivo.txt  # Média
awk '{max = ($1 > max) ? $1 : max} END {print max}' arquivo.txt  # Máximo
awk 'BEGIN {FS=":"} {print $1}' arquivo.txt # Define separador no BEGIN
awk '{print $1, length($1)}' arquivo.txt   # Comprimento do campo
awk '{gsub(/old/, "new", $0); print}' arquivo.txt  # Substituição
awk 'NR==1 || NR==10' arquivo.txt           # Linhas 1 e 10
awk 'NR>=5 && NR<=10' arquivo.txt          # Linhas 5 a 10
awk '{if ($2 > 50) print $1, "Aprovado"; else print $1, "Reprovado"}' arquivo.txt
```

#### `cut` - Extrair colunas

```bash
cut -d: -f1 /etc/passwd                     # Primeira coluna, delimitador :
cut -d' ' -f1-3 arquivo.txt                 # Colunas 1 a 3, delimitador espaço
cut -c1-10 arquivo.txt                      # Primeiros 10 caracteres

# Mais exemplos úteis
cut -d',' -f2 arquivo.csv                   # Segunda coluna de CSV
cut -d: -f1,3 /etc/passwd                   # Colunas 1 e 3
cut -d: -f1-3 /etc/passwd                   # Colunas 1 a 3
cut -d: -f3- /etc/passwd                    # Da coluna 3 até o fim
cut -c1-5,10-15 arquivo.txt                # Caracteres 1-5 e 10-15
cut -c-10 arquivo.txt                       # Primeiros 10 caracteres
cut -c10- arquivo.txt                       # Do caractere 10 até o fim
cut -d',' -f2 --complement arquivo.csv     # Todas as colunas exceto a 2
cut -d' ' -f1 --output-delimiter='|' arquivo.txt  # Muda delimitador de saída
```

#### `sort` - Ordenar

```bash
sort arquivo.txt                            # Ordenação alfabética
sort -n arquivo.txt                         # Ordenação numérica
sort -r arquivo.txt                         # Ordem reversa
sort -k2 arquivo.txt                        # Ordenar pela coluna 2
sort -u arquivo.txt                         # Remove duplicatas

# Mais exemplos úteis
sort -n -k2 arquivo.txt                     # Numérico pela coluna 2
sort -k2,2 -k3,3n arquivo.txt               # Ordena por coluna 2, depois 3 (numérica)
sort -t: -k3 -n /etc/passwd                 # Ordena por coluna 3 (numérica), delimitador :
sort -r -k2 arquivo.txt                     # Reverso pela coluna 2
sort -u -k1 arquivo.txt                     # Remove duplicatas baseado na coluna 1
sort -f arquivo.txt                         # Case-insensitive
sort -M arquivo.txt                         # Ordena por mês (Jan, Feb, etc)
sort -h arquivo.txt                         # Ordena por tamanho humano (1K, 2M, etc)
sort -V arquivo.txt                         # Ordenação de versão (1.2.10 > 1.2.9)
sort arquivo1.txt arquivo2.txt              # Ordena múltiplos arquivos
sort -o saida.txt arquivo.txt                # Salva em arquivo
sort -c arquivo.txt                         # Verifica se já está ordenado
sort -R arquivo.txt                         # Embaralha (random)
sort -T /tmp arquivo.txt                    # Diretório temporário para arquivos grandes
```

---

## 7. Exercícios Práticos

> **💡 Dica**: Tente resolver os exercícios antes de consultar as respostas. Use os arquivos na pasta `pratica/` para testar seus comandos. As soluções estão disponíveis em `aula-01-respostas.md`.

### Exercício 1: Variáveis e Expansões

1. Crie uma variável chamada `PROJETO` com o valor "MeuProjeto"
2. Use brace expansion para criar 5 arquivos: `arquivo1.txt`, `arquivo2.txt`, ..., `arquivo5.txt`
3. Use glob para listar apenas os arquivos `.txt`
4. Use command substitution para criar um arquivo chamado `backup-YYYYMMDD.txt` (onde YYYYMMDD é a data atual)

**Arquivos para prática**: Use `pratica/01-variaveis/` e `pratica/02-expansoes/`

### Exercício 2: Navegação e Manipulação

1. Crie a seguinte estrutura de diretórios: `projeto/backup/` e `projeto/docs/`
2. Copie todos os arquivos `.txt` para `projeto/backup/`
3. Liste o conteúdo de `projeto/backup/` de forma detalhada
4. Verifique seu diretório atual com `pwd`

**Arquivos para prática**: Use `pratica/05-navegacao/` e `pratica/06-arquivos/`

### Exercício 3: Redirecionamento

1. Liste os arquivos do diretório atual e salve em `lista.txt`
2. Anexe a data atual ao final de `lista.txt`
3. Crie um arquivo `teste.txt` com o conteúdo "Hello World"
4. Conte as linhas de `teste.txt` usando redirecionamento de entrada

**Arquivos para prática**: Use `pratica/03-redirecionamento/`

### Exercício 4: Pipes e Processamento

1. Liste todos os arquivos `.txt`, ordene-os e salve em `ordenados.txt`
2. Conte quantos arquivos `.txt` existem
3. Use `head` para ver as primeiras 3 linhas de `lista.txt`
4. Crie um pipeline que encontre arquivos `.log`, conte-os e salve o resultado

**Arquivos para prática**: Use `pratica/04-pipes/`

### Exercício 5: Busca e Filtragem

1. Crie um arquivo `dados.txt` com várias linhas de texto
2. Use `grep` para encontrar linhas que contenham "erro" (case-insensitive)
3. Use `find` para localizar todos os arquivos modificados hoje
4. Combine `find` e `grep` para buscar "erro" em todos os arquivos `.txt`

**Arquivos para prática**: Use `pratica/08-busca/`

### Exercício 6: Processamento de Texto

1. Crie um arquivo `notas.txt` com colunas (nome e nota): `João 85`, `Maria 92`, `Pedro 78`
2. Use `awk` para calcular a média das notas
3. Use `cut` para extrair apenas os nomes
4. Use `sort` para ordenar por nota (decrescente)

**Arquivos para prática**: Use `pratica/09-texto/notas.txt`

### Exercício 7: Comando Completo

Crie um script que:
1. Liste todos os arquivos `.txt` no diretório atual
2. Para cada arquivo, conte as linhas
3. Ordene os resultados por número de linhas (maior para menor)
4. Salve os 5 arquivos com mais linhas em um arquivo `top5.txt`

**Arquivos para prática**: Use qualquer diretório com arquivos `.txt`

### Exercício 8: Desafio Final

Crie um pipeline que:
1. Encontre todos os arquivos `.log` no diretório atual e subdiretórios
2. Busque por linhas contendo "ERROR" ou "WARN"
3. Conte quantas ocorrências foram encontradas
4. Salve o resultado em `erros_encontrados.txt`

**Arquivos para prática**: Use `pratica/08-busca/` que contém arquivos `.log`

---

📝 **Soluções**: Consulte `aula-01-respostas.md` para ver as respostas detalhadas de todos os exercícios.

---

## 8. Dicas e Boas Práticas

### Verificar antes de executar comandos destrutivos

```bash
# Antes de rm -rf, verifique o que será deletado
find . -name "*.tmp"  # Veja o resultado primeiro
# Depois execute:
find . -name "*.tmp" -delete
```

### Usar modo interativo quando possível

```bash
rm -i arquivo.txt     # Pergunta antes de deletar
cp -i origem dest     # Pergunta se arquivo já existe
mv -i origem dest     # Pergunta se arquivo já existe
```

### Construir pipelines gradualmente

```bash
# Teste cada etapa antes de combinar:
find . -name "*.log"
find . -name "*.log" | head
find . -name "*.log" | head | xargs wc -l
```

### Documentar comandos complexos

```bash
# Comentários em scripts ajudam a entender depois
# Encontrar arquivos grandes e ordenar
find . -type f -size +10M | sort
```

---

## 📌 Resultado Esperado

Após completar esta aula e os exercícios, você deve ser capaz de:

✅ Manipular o sistema via CLI com fluidez  
✅ Usar variáveis de ambiente efetivamente  
✅ Aplicar expansões glob, brace e command substitution  
✅ Controlar entrada e saída com redirecionamento  
✅ Criar pipelines poderosos com pipes  
✅ Utilizar comandos fundamentais de forma eficiente  
✅ Combinar múltiplos comandos para resolver problemas complexos  

---

## 🔗 Próximos Passos

- Prática contínua: use o terminal diariamente
- Explore man pages: `man comando`
- Experimente combinações diferentes de comandos
- Crie seus próprios aliases e funções para tarefas repetitivas

---

**Bons estudos! 🚀**
