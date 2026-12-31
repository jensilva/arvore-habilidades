# VFX Tracker — Árvore de Habilidades

🚀 **[Acessar o App Online](https://jensilva.github.io/arvore-habilidades/)**

Um rastreador interativo de evolução para **VFX para Jogos** (do **LVL 0** ao **LVL 100**), inspirado no conceito de *skill tree* de RPG e construído com visual **Material UI Dark Theme**.

---

## ✨ Principais Funcionalidades

### Árvore de Habilidades Interativa (`LVL 0 → LVL 100`)
Conectores dinâmicos em SVG ligam os pré-requisitos entre os **6 níveis de domínio**:

- **LVL 0 — Fundamentos:** Teoria das Cores, Silhueta e Forma, Princípios da Animação
- **LVL 15 — Ferramentas & Texturas:** Texturas e Ruído, Flipbooks 2D, Modelagem 3D Básica
- **LVL 35 — Partículas & Shaders:** Sistemas de Partículas, Shaders e Materiais
- **LVL 55 — Efeitos & Gameplay:** VFX de Combate, Sincronia e Câmera
- **LVL 75 — Técnico & Otimização:** Simulações de Fluidos, Otimização & Performance
- **LVL 100 — Domínio & Direção:** Direção de Arte VFX

### Modo Árvore e Modo Lista
- Alterne entre o **grafo visual completo** (com rolagem horizontal em telas menores) e uma **visão em lista** otimizada para celular.

### Painel de Detalhes por Habilidade
- Alteração manual de status (**Bloqueado**, **Em Progresso**, **Concluído**).
- **Exercícios Ativos:** adicione tarefas com tempo estimado (ex.: `45m`, `1.5h`, `3h`), marque como concluídas e edite o tempo inline.
- **Cursos Vinculados:** salve nome, plataforma/instrutor, duração, status e link direto para o curso.
- **Anotações livres:** campo com salvamento automático para resumos, atalhos e dúvidas.

### Habilidades Personalizadas
- Adicione novas habilidades em qualquer nível usando o botão **`+`** no cabeçalho.

### Visões Extras na Barra Superior
- **Meus Cursos:** visão consolidada de todos os cursos cadastrados.
- **Exercícios:** checklist geral de todas as tarefas da árvore.
- **Análises:** resumo de habilidades concluídas, em progresso, exercícios feitos e carga horária total estimada.

### Produtividade e Segurança
- **Busca instantânea e filtros rápidos:** *Todas*, *Disponíveis*, *Em Progresso*, *Concluídas* e *Com Cursos*.
- **Desfazer (`Ctrl+Z`):** reverta alterações recentes rapidamente.
- **Exportar / Importar Backup (`JSON`):** salve ou transfira seus dados entre dispositivos.
- **Modal Sobre o App (`v2.0`):** exibe versão, data de release e créditos.

---

## 🎨 Visual e Tecnologias

- **Interface:** Material UI Dark Theme (`#121216`, degradê `#9D6BFF` → `#F472B6`)
- **Estrutura:** arquivo único em HTML, CSS e JavaScript (`index.html`)
- **Persistência:** `localStorage` (salvo localmente no navegador)

---

## ℹ️ Sobre

- **Versão:** `v2.0`
- **Data de release:** `31 de dezembro de 2026`
- **Créditos:** Desenhado por **Jenn Silva** com assistência do **Gemini**
