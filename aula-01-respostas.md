# Respostas dos Exercícios - Aula 01: Shell e Ambiente de Usuário

> **Importante**: Tente resolver os exercícios antes de consultar as respostas. A prática é essencial para o aprendizado!

---

## Exercício 1: Variáveis e Expansões

**Solução:**

```bash
export PROJETO="MeuProjeto"
touch arquivo{1..5}.txt
ls *.txt
touch backup-$(date +%Y%m%d).txt
```

**Explicação:**
- `export` torna a variável disponível para processos filhos
- Brace expansion `{1..5}` gera números de 1 a 5
- Glob `*.txt` lista todos os arquivos .txt
- Command substitution `$(date +%Y%m%d)` insere a data no formato YYYYMMDD

---

## Exercício 2: Navegação e Manipulação

**Solução:**

```bash
mkdir -p projeto/{backup,docs}
cp *.txt projeto/backup/
ls -lh projeto/backup/
pwd
```

**Explicação:**
- `mkdir -p` cria diretórios e subdiretórios se não existirem
- Brace expansion cria múltiplos diretórios de uma vez
- `cp *.txt` copia todos os arquivos .txt
- `ls -lh` mostra lista detalhada com tamanhos legíveis

---

## Exercício 3: Redirecionamento

**Solução:**

```bash
ls > lista.txt
date >> lista.txt
echo "Hello World" > teste.txt
wc -l < teste.txt
```

**Explicação:**
- `>` sobrescreve o arquivo (ou cria se não existir)
- `>>` anexa ao final do arquivo
- `<` redireciona entrada do arquivo para o comando

---

## Exercício 4: Pipes e Processamento

**Solução:**

```bash
ls *.txt | sort > ordenados.txt
ls *.txt | wc -l
head -n 3 lista.txt
find . -name "*.log" | wc -l > contagem_logs.txt
```

**Explicação:**
- Pipe `|` conecta saída de um comando à entrada de outro
- `sort` ordena alfabeticamente
- `wc -l` conta linhas
- `head -n 3` mostra apenas as 3 primeiras linhas

---

## Exercício 5: Busca e Filtragem

**Solução:**

```bash
echo -e "linha 1\nlinha com erro\nlinha 3\noutro erro" > dados.txt
grep -i "erro" dados.txt
find . -mtime 0 -type f
find . -name "*.txt" -exec grep -i "erro" {} \;
```

**Explicação:**
- `-e` no echo permite interpretar sequências de escape como `\n`
- `grep -i` busca case-insensitive
- `find -mtime 0` encontra arquivos modificados hoje
- `-exec` executa comando para cada arquivo encontrado

---

## Exercício 6: Processamento de Texto

**Solução:**

```bash
echo -e "João 85\nMaria 92\nPedro 78" > notas.txt
awk '{sum += $2; count++} END {print "Média:", sum/count}' notas.txt
cut -d' ' -f1 notas.txt
sort -k2 -rn notas.txt
```

**Explicação:**
- `awk` acumula valores na coluna 2 e calcula média no final
- `cut -d' ' -f1` extrai primeira coluna (delimitador espaço)
- `sort -k2 -rn` ordena pela coluna 2, numérica, reversa

---

## Exercício 7: Comando Completo

**Solução:**

```bash
for arquivo in *.txt; do
    linhas=$(wc -l < "$arquivo")
    echo "$linhas $arquivo"
done | sort -rn | head -5 > top5.txt
```

**Explicação:**
- Loop `for` itera sobre todos os arquivos .txt
- `wc -l < "$arquivo"` conta linhas de cada arquivo
- `sort -rn` ordena numericamente em ordem reversa
- `head -5` pega os 5 primeiros resultados

---

## Exercício 8: Desafio Final

**Solução:**

```bash
find . -name "*.log" -exec grep -E "ERROR|WARN" {} \; | wc -l > erros_encontrados.txt
```

**Alternativa mais eficiente:**

```bash
find . -name "*.log" | xargs grep -E "ERROR|WARN" | wc -l > erros_encontrados.txt
```

**Explicação:**
- `find` localiza todos os arquivos .log
- `grep -E` usa expressão regular estendida (permite |)
- `wc -l` conta o número de linhas encontradas
- `xargs` é mais eficiente que `-exec` para muitos arquivos

---

## Dicas Adicionais

### Variáveis e Expansões
- Use `echo $VARIAVEL` para verificar o valor
- Brace expansion funciona com letras: `{a..z}`
- Command substitution pode ser aninhado: `$(echo $(date))`

### Redirecionamento
- `2>&1` redireciona stderr para stdout
- `/dev/null` descarta saída completamente
- Use `tee` para ver e salvar simultaneamente: `comando | tee arquivo.txt`

### Pipes
- Pipes podem ser encadeados: `cmd1 | cmd2 | cmd3 | cmd4`
- Use `head` e `tail` para verificar pipelines longos
- `tee` pode ser usado no meio de um pipeline

### Busca
- `grep -l` mostra apenas nomes dos arquivos com match
- `find -maxdepth 1` limita profundidade da busca
- Combine `find` e `grep` para buscas poderosas

### Texto
- `awk` é uma linguagem completa de processamento
- `sed` é excelente para substituições simples
- `sort` pode ordenar por múltiplas colunas: `sort -k1,1 -k2,2n`

---

**Bons estudos! 🚀**
