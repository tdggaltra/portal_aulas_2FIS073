# 2FIS073 — Física Básica I · UEL
### Portal de Aulas Interativas

**Prof. Dr. Tiago Dutra Galvão**  
Departamento de Física · Centro de Ciências Exatas  
Universidade Estadual de Londrina (UEL) · 2026.1

---

## 📂 Estrutura de Arquivos

```
/  (raiz do repositório)
│
├── index.html                          ← Portal principal (esta página)
│
└── slides/
    ├── cronograma_2FIS073.html
    ├── aula_01_apresentacao_2FIS073.html
    ├── aula_02_vetores_2FIS073.html
    ├── aula_03_cinematica1d_2FIS073.html
    ├── aula_04_cinematica2d_2FIS073.html
    ├── aula_05_mov_relativo_2FIS073.html
    ├── aula_06_leis_newton_2FIS073.html
    ├── aula_07_atrito_aplicacoes_2FIS073.html
    └── ... (novas aulas adicionadas aqui)
```

> **Importante:** todos os arquivos de slides devem estar dentro da pasta `slides/`.  
> O `index.html` já referencia os arquivos com o prefixo `slides/`.

---

## 🚀 Deploy no GitHub Pages

### 1. Criar o repositório

```bash
# No GitHub, criar um repositório público com o nome desejado.
# Exemplo: fisica-basica-uel
```

### 2. Clonar e adicionar os arquivos

```bash
git clone https://github.com/SEU_USUARIO/fisica-basica-uel.git
cd fisica-basica-uel

# Copiar index.html para a raiz
# Criar a pasta slides/ e copiar todos os HTMLs das aulas

mkdir slides
cp caminho/para/os/slides/*.html slides/
```

### 3. Fazer o commit e push

```bash
git add .
git commit -m "Adicionar portal e aulas 01–07"
git push origin main
```

### 4. Ativar o GitHub Pages

1. Acessar o repositório no GitHub
2. Ir em **Settings → Pages**
3. Em **Source**, selecionar `Deploy from a branch`
4. Selecionar branch `main` e pasta `/ (root)`
5. Clicar em **Save**

Após alguns minutos, o site estará disponível em:  
`https://SEU_USUARIO.github.io/fisica-basica-uel/`

---

## ➕ Adicionar uma nova aula

1. Colocar o arquivo HTML em `slides/`
2. Adicionar um card no `index.html` — remover a classe `soon` e adicionar o `href` correto
3. Fazer commit e push

Exemplo de card disponível:
```html
<a class="lesson-card" href="slides/aula_08_forca_centripeta_2FIS073.html" target="_blank">
    <span class="lesson-num">08</span>
    <div class="lesson-info">
        <div class="lesson-title">Força Centrípeta e Dinâmica Circular</div>
        <div class="lesson-desc">Condição centrípeta, curvas e loopings</div>
        <div class="lesson-date">26/03/2026 · Cap. 6</div>
    </div>
    <span class="lesson-arrow">→</span>
</a>
```

---

## 📊 Avaliações

| Instrumento | Peso | Data       |
|-------------|------|------------|
| Lista L1    | 2    | 09/04/2026 |
| Questionário Q1 | 8 | 14/04/2026 |
| Lista L2    | 2    | 16/06/2026 |
| Questionário Q2 | 8 | 18/06/2026 |

**Aprovação:** Média ≥ 6,0 e frequência ≥ 75%  
**Fórmula:** (L1×2 + L2×2 + Q1×8 + Q2×8) / 20

---

## 📖 Bibliografia Principal

- HALLIDAY, D.; RESNICK, R.; WALKER, J. **Fundamentos de Física Vol. 1**
- NUSSENZVEIG, H. M. **Curso de Física Básica — Vol. 1**
- PÁDUA, A.B.; PÁDUA, C.G. **Mecânica: uma coletânea de problemas**
