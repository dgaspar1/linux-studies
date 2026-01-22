# Estrutura de Prática - Aula 01

Esta pasta contém arquivos e diretórios organizados para praticar os conceitos da Aula 01: Shell e Ambiente de Usuário.

## 📂 Estrutura de Diretórios

### 01-variaveis/
Arquivos para praticar variáveis de ambiente:
- `config.txt` - Arquivo de configuração de exemplo
- `script.sh` - Script de exemplo que usa variáveis

**Comandos para praticar:**
```bash
cd pratica/01-variaveis/
export PROJETO="MeuProjeto"
echo $PROJETO
source script.sh
```

### 02-expansoes/
Arquivos para praticar expansões (glob, brace, command substitution):
- `arquivo1.txt`, `arquivo2.txt`, `arquivo3.txt` - Para glob
- `doc1.txt`, `doc2.txt` - Para padrões específicos
- `app.log` - Para arquivos de log

**Comandos para praticar:**
```bash
cd pratica/02-expansoes/
ls *.txt
ls doc*
touch arquivo{4..6}.txt
echo "Total: $(ls *.txt | wc -l) arquivos"
```

### 03-redirecionamento/
Arquivos para praticar redirecionamento:
- `dados-originais.txt` - Para redirecionamento de entrada

**Comandos para praticar:**
```bash
cd pratica/03-redirecionamento/
ls > lista.txt
cat dados-originais.txt > copia.txt
wc -l < dados-originais.txt
ls arquivo-inexistente 2> erros.txt
```

### 04-pipes/
Arquivos para praticar pipes e pipelines:
- `lista-nomes.txt` - Para ordenação e filtragem
- `numeros.txt` - Para processamento numérico

**Comandos para praticar:**
```bash
cd pratica/04-pipes/
cat lista-nomes.txt | sort
cat numeros.txt | sort -n
cat lista-nomes.txt | grep -i "a" | sort
```

### 05-navegacao/
Estrutura de diretórios para navegação:
- `subdir1/arquivo1.txt` - Subdiretório 1
- `subdir2/arquivo2.txt` - Subdiretório 2
- `.arquivo-oculto` - Arquivo oculto

**Comandos para praticar:**
```bash
cd pratica/05-navegacao/
ls -la
ls -R
cd subdir1
cd ..
pwd
```

### 06-arquivos/
Arquivos para copiar, mover e remover:
- `origem.txt` - Para copiar
- `para-renomear.txt` - Para renomear com mv
- `para-remover.txt` - Para remover

**Comandos para praticar:**
```bash
cd pratica/06-arquivos/
cp origem.txt copia.txt
mv para-renomear.txt renomeado.txt
rm para-remover.txt
ln -s origem.txt link.txt
```

### 07-visualizacao/
Arquivos de diferentes tamanhos:
- `arquivo-pequeno.txt` - Para praticar `cat`
- `arquivo-medio.txt` - Para praticar `less`
- `arquivo-grande.txt` - Para praticar `head` e `tail`

**Comandos para praticar:**
```bash
cd pratica/07-visualizacao/
cat arquivo-pequeno.txt
less arquivo-medio.txt
head -n 10 arquivo-grande.txt
tail -n 10 arquivo-grande.txt
head -n 20 arquivo-grande.txt | tail -n 5
```

### 08-busca/
Arquivos e logs para buscar:
- `texto1.txt`, `texto2.txt`, `texto3.txt` - Para busca básica
- `subdir/texto4.txt` - Para busca recursiva
- `app1.log`, `app2.log` - Para buscar em logs

**Comandos para praticar:**
```bash
cd pratica/08-busca/
grep "erro" *.txt
grep -i "erro" *.txt
grep -r "erro" .
find . -name "*.log"
find . -name "*.txt" -exec grep -i "erro" {} \;
```

### 09-texto/
Arquivos de dados para processamento:
- `notas.txt` - Para processamento com awk e cut
- `usuarios.txt` - Para processar dados delimitados
- `dados.csv` - Para processar CSV
- `texto-para-sed.txt` - Para substituições
- `lista-duplicada.txt` - Para ordenação e remoção de duplicatas

**Comandos para praticar:**
```bash
cd pratica/09-texto/
awk '{print $1}' notas.txt
cut -d' ' -f1 notas.txt
sort notas.txt
sed 's/velho/novo/g' texto-para-sed.txt
sort -u lista-duplicada.txt
```

## 💡 Dicas de Uso

1. **Navegue pelos diretórios**: Use `cd` para entrar em cada diretório e explore os arquivos
2. **Experimente os comandos**: Tente diferentes variações dos comandos mostrados
3. **Combine comandos**: Use pipes para combinar múltiplos comandos
4. **Leia a aula**: Consulte `aula-01-shell-ambiente-usuario.md` para entender cada conceito
5. **Pratique os exercícios**: Use estes arquivos para resolver os exercícios da aula

## 🔄 Restaurar Arquivos

Se você deletar ou modificar arquivos durante a prática, você pode:
- Recriar os arquivos manualmente
- Usar `git checkout` se estiver usando controle de versão
- Consultar a aula para ver exemplos de criação de arquivos

## 📚 Próximos Passos

Após praticar com estes arquivos:
1. Complete os exercícios da aula
2. Consulte `aula-01-respostas.md` para verificar suas soluções
3. Experimente criar seus próprios arquivos e estruturas
4. Pratique diariamente para fixar o conhecimento

Bons estudos! 🚀
