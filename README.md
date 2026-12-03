<div align="center">

  <!-- Logo Geométrica Centralizada -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/logo-paralaxe-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/logo-paralaxe-light.svg">
    <img height="85" src="img/logo-paralaxe-dark.svg" alt="Logo Paralaxe">
  </picture>

  <br>

  <!-- Tipografia Editorial Estilo 'The Seasons' -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/title-paralaxe-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/title-paralaxe-light.svg">
    <img height="48" src="img/title-paralaxe-dark.svg" alt="PARALAXE">
  </picture>

  <p><em>Dois pontos de vista. Um diagnóstico seguro.</em></p>

</div>

*ⓘ Este repositório centraliza a documentação de pesquisa em Interação Humano-Computador (IHC) e o código-fonte do protótipo funcional do **Paralaxe**. O artefato foi desenvolvido na disciplina de Concepção de Artefatos Digitais (CAD) do Centro de Informática da Universidade Federal de Pernambuco (CIn-UFPE), sob orientação do Prof. Dr. Alex Sandro Gomes.*

🔗 **Acesso ao Protótipo Funcional (Live Demo):** [*Paralaxe-XAI*](https://jhon-victor-ramos.github.io/paralaxe-pacs-xai/)

*(Para experiência fiel de estação radiológica, acesse pelo desktop e pressione `F11` para Tela Cheia).*

---

## 1. O Problema e a Proposta de Valor
Em UPAs (unidades de pronto atendimento), UTIs e hospitais do interior do SUS, médicos clínicos (que são não-radiologistas) frequentemente precisam tomar decisões **muito** importantes diante de **radiografias de tórax com baixa qualidade técnica** (erro de penetrância, subexposição e ruído estrutural) sem um radiologista laudando na ponta.

A insegurança diagnóstica gera o **loop do retrabalho**: a imagem é desprezada e o exame é repetido — dobrando o custo de insumos, travando o fluxo da emergência e submetendo pacientes vulneráveis à **dupla exposição à radiação**.

O **Paralaxe** atua como um *Plugin* nativo no visualizador PACS do hospital, combinando o **olhar clínico humano** com o **olhar computacional da IA Explicável (XAI)** (*Second Reader* / *Human-in-the-Loop*).

---

## 2. Arquitetura da Interface e Funcionalidades (Versão 2)
O protótipo foi construído em *Front-End* puro utilizando a técnica do **Mágico de Oz** para avaliação empírica de usabilidade mediante o protocolo **Think-Aloud**:

* **Auditoria Automática de Aquisição (`QA-SNR`):** Detecta ruído estrutural severo (ex.: 78%) e notifica falhas técnicas de subexposição antes que o exame seja descartado.
* **Restauração Digital (*Enhanced / Denoise*):** Filtro de realce em 1 clique que recupera a visualização de estruturas anatômicas ocultas (como anéis traqueais, parênquima pulmonar e contornos do mediastino).
* **Modo *Both (Lado a Lado)*:** Exibe simultaneamente a aquisição original 100% pura (à esquerda) e a imagem restaurada com suporte de IA (à direita), prevenindo o **Viés de Automação**.
* **Mapa de Calor (*Grad-CAM*) com Controle de Opacidade (`0%` a `100%`):** Permite ao médico atenuar ou ocultar a camada da IA em tempo real para inspecionar o tecido puro.
* **Explicabilidade Aberta no Painel Lateral (XAI):** Exibe o score de predição (`91%`), tag ancorada na Região de Interesse (ROI) e a base de evidência clínica textual diretamente visível sem exigir cliques em ícones ocultos.
* **Escalonamento de Exceção:** Canal integrado para segunda opinião remota em casos limítrofes inconclusivos.

<div align="center">
  <p>
    <img src="AI Warning — Paralaxe PACS - Estação de Diagnóstico Clínico.png" alt="Auditoria Automática QA-SNR" width="100%" /><br />
    <sub><b>Figura 1: Aviso sobre qualidade da imagem antes da <br /> aplicação da análise feita por IA (AI Warning / QA-SNR)</b></sub>
  </p>
  <br />
  <p>
    <img src="Both Mode - Paralaxe PACS — Estação de Diagnóstico Clínico.png" alt="Modo Both Lado a Lado" width="100%" /><br />
    <sub><b>Figura 2: Modo `Both` <br /> (imagem original x aprimorada)</b></sub>
  </p>
  <br />
  <p>
    <img src="AI Analysis — Paralaxe PACS - Estação de Diagnóstico Clínico.png" alt="Análise de IA e Grad-CAM" width="100%" /><br />
    <sub><b>Figura 3: Explicabilidade aberta <br /> e Grad-CAM (AI Analysis)</b></sub>
  </p>
  <br />
  <p>
    <img src="Telelaudo — Paralaxe PACS - Estação de Diagnóstico Clínico.png" alt="Escalonamento de Exceção" width="100%" /><br />
    <sub><b>Figura 4: Segunda opinião — funcionalidade <br /> ainda sendo testada e sob avaliação</b></sub>
  </p>
</div>


---

## 3. Evolução Guiada por Testes de Usabilidade (`v1` ➔ `v2` ➔ `v3`)
O projeto passou por validação em campo com **7 profissionais da área de saúde e tecnologia médica** (cirurgião, clínica de emergência, supervisor de radiologia, médico/founder de HealthTech de IA, cardiologista, avaliador de fluxo e especialista em governança de IA):

| Versão | Foco Clínico | Achados nos Testes (*Think-Aloud*) | Ajustes Implementados |
| :--- | :--- | :--- | :--- |
| **v1 (Piloto)** | Raio-X de Punho / Tórax Inicial | • Médico corrigiu falso positivo da IA (quebra do viés de automação).<br>• Falha de *signifier* na sigla acadêmica `"XAI"` (acionada apenas porque piscava).<br>• `0%` de descoberta autônoma do ícone `(i)` isolado no rodapé. | • Migração de escopo de fraturas ósseas para **patologias sutis em Raio-X de Tórax**.<br>• Substituição do rótulo `"XAI"` por **`"Filtro IA"`**.<br>• Eliminação do `(i)` escondido e integração da **Justificativa Clínica aberta** no card lateral. |
| **v2 (Atual)** | Raio-X de Tórax (Pneumonia / Mediastino) | • Identificação clínica imediata de **mediastino alargado** e anéis da traqueia após ativar o modo *Enhanced*.<br>• Validação da retenção do exame na UTI (evitando repetição e dupla radiação). | • Preservação da imagem `Original` 100% limpa no modo `Both`.<br>• Presets radiológicos dedicados (`PULMÃO` e `MEDIASTINO`).<br>• Tag `IA • 91%` ancorada diretamente sobre o mapa de calor. |
| **v3 (Roadmap)** | Visão de Futuro | • Demanda por ancoragem visual histórica além do percentual de predição e adaptação para monitores comuns. | • **Raciocínio Baseado em Casos (CBR):** Barra lateral com casos semelhantes validados.<br>• Calibração adaptativa para telas não-OLED. |

---

## 4. Controles de Simulação (Para Avaliadores / Mágico de Oz)
Durante os testes de usabilidade, o protótipo responde tanto a cliques diretos nos componentes quanto a atalhos de teclado:

* `Seta Direita (→)` ou clique em **`Filtro IA`**: Avança pelos 3 estados (`1. Imagem RAW com Ruído` ➔ `2. Modal de Auditoria QA` ➔ `3. Assistente XAI + Grad-CAM`).
* `Seta Esquerda (←)`: Retorna ao estado anterior.
* `Shift + Clique` sobre o exame: Recalibra dinamicamente as coordenadas (`X, Y`) do Mapa de Calor e da tag `IA • 91%`.

---

## 5. Diretrizes Técnicas de Viabilidade (Visão de Implementação)
* **Privacidade (*Privacy by Design* / LGPD):** Arquitetura projetada para execução *On-Premise* ou via desidentificação automática das tags DICOM antes da inferência.
* **Mitigação de *Overfitting*:** Estratégia de treinamento baseada em *Data Augmentation* com injeção sintética de ruído gaussiano e subexposição sobre bases públicas (*NIH ChestX-ray14* e *CheXpert Stanford*).

---

## 6. Equipe 07 (CIn-UFPE — 2026.2)
* **Clarice Carvalho** (`ccfsp`)
* **Gabriel Henrique** (`ghps3`)
* **Jhon Victor** (`jvrm`)
* **Juan Vinicius** (`jvtmfg`)
* **Maria Luiza** (`mlsn`)
