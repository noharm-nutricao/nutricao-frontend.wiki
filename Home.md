# NITRA — Módulo Nutricional · Wiki do Frontend

> Módulo de Nutrição Hospitalar integrado à plataforma NoHarm.
> Stack: ReactJS · Redux Toolkit · TypeScript · Axios · Yarn
> Repositório: `noharm-nutricao/nutricao-frontend`
> Branch principal: `main`

> **Status do documento:** As seções marcadas com **(a implementar)** descrevem
> componentes ainda não presentes no repositório — são a especificação do que
> será desenvolvido nas próximas sprints. O restante documenta a estrutura e
> padrões já definidos (fork de `noharm-ai/frontend`).

---

## Índice

1. [Visão geral](#1-visão-geral)
2. [Pré-requisitos e instalação](#2-pré-requisitos-e-instalação)
3. [Estrutura de pastas](#3-estrutura-de-pastas)
4. [Stack e dependências](#4-stack-e-dependências)
5. [Variáveis de ambiente](#5-variáveis-de-ambiente)
6. [Camada de serviço — API](#6-camada-de-serviço--api)
7. [Estado global — Redux](#7-estado-global--redux)
8. [Componentes e páginas](#8-componentes-e-páginas)
9. [Filas de prioridade](#9-filas-de-prioridade)
10. [Testes](#10-testes)
11. [Scripts disponíveis](#11-scripts-disponíveis)
12. [Convenções e padrões](#12-convenções-e-padrões)

---

## 1. Visão geral

O frontend do NITRA é um módulo ReactJS integrado ao painel hospitalar NoHarm.
É um fork de `noharm-ai/frontend`, reaproveitando autenticação JWT, componentes
de UI e padrões de estado já existentes na plataforma.

O módulo exibe o painel de leitos com priorização clínica automática e o modal
de atendimento com quatro tabs funcionais, cobrindo os três campos clínicos:

| Campo | Responsabilidade do Frontend |
|---|---|
| Campo 1 — Risco Nutricional | Exibir scores NRS-2002 e mNUTRIC calculados pelo backend; formulário manual de APACHE II e SOFA para UTI |
| Campo 2 — Diagnóstico GLIM | Checkboxes de critérios fenotípicos e etiológicos; banner de resultado em tempo real; POST /glim |
| Campo 3 — Instabilidade | Listar alertas por tipo e severidade; reconhecimento com optimistic update |

**Princípio central:** todos os scores são calculados pelo backend. O frontend
apenas exibe dados retornados pela API — nunca recalcula scores no cliente.

---

## 2. Pré-requisitos e instalação

**Requisitos:**
- Node.js 18+
- Yarn

**Instalação:**
```bash
git clone https://github.com/noharm-nutricao/nutricao-frontend.git
cd nutricao-frontend
yarn install
```

**Rodar em desenvolvimento:**
```bash
yarn start
```

Acesse em: `http://localhost:3000`

**Build de produção:**
```bash
yarn build
```

**Rodar testes:**
```bash
yarn test
yarn test:e2e
```

---

## 3. Estrutura de pastas

```
nutricao-frontend/
├── public/                            # Assets estáticos
├── docker/                            # Configurações Docker para deploy
├── .github/workflows/                 # Pipelines CI/CD (GitHub Actions)
│
└── src/
    ├── index.tsx                      # Entrypoint React
    ├── App.tsx                        # Roteamento raiz
    │
    ├── services/
    │   ├── api.js                     # Instância Axios centralizada (NoHarm base)
    │   └── nutritional/
    │       └── api.ts                 # (a criar) Camada de serviço do módulo
    │
    ├── store/
    │   ├── index.ts                   # Configuração do Redux store
    │   ├── slices/
    │   │   └── nutritionalSlice.ts    # (a criar) Slice + thunks do módulo
    │   └── selectors/
    │       └── nutritionalSelectors.ts # (a criar) Seletores de filas
    │
    ├── pages/
    │   └── Nutritional/
    │       └── Dashboard.tsx          # (a criar) Painel principal de leitos
    │
    └── components/
        └── Nutritional/
            ├── PatientGrid/           # (a criar) Grid de cards de leitos
            ├── PatientCard/           # (a criar) Card individual de paciente
            ├── ScoreBox/              # (a criar) Exibição de score com breakdown
            ├── ApacheSofaForm/        # (a criar) Formulário manual UTI
            ├── Modal/
            │   ├── PatientModal.tsx   # (a criar) Shell do modal com 4 tabs
            │   ├── TabResumo/         # (a criar) Campo 1 + GLIM read-only + alertas
            │   ├── TabGlim/           # (a criar) Diagnóstico GLIM com checkboxes
            │   ├── TabAvaliacao/      # (a criar) Conduta + metas + histórico
            │   └── TabInstabilidade/  # (a criar) Alertas Campo 3 + reconhecimento
            └── QueueBar/              # (a criar) Barra de filas de prioridade
```

---

## 4. Stack e dependências

| Pacote | Versão | Uso |
|---|---|---|
| React | 18+ | Framework principal |
| TypeScript | 5+ | Tipagem estática |
| Redux Toolkit | latest | Gerenciamento de estado global |
| Axios | latest | Cliente HTTP com interceptors JWT |
| React Router | 6+ | Roteamento (herdado do NoHarm) |
| Ant Design | latest | Biblioteca de componentes UI (herdado) |
| Styled Components | latest | Estilização (herdado) |
| Yarn | - | Gerenciador de pacotes |

**Scripts de teste:**
- Jest + React Testing Library (testes unitários)
- Playwright (testes E2E)

---

## 5. Variáveis de ambiente

Criar arquivo `.env` na raiz:

```env
# URL base da API backend
REACT_APP_API_URL=http://localhost:5000

# Feature flag para dados mockados (desenvolvimento sem backend)
VITE_USE_MOCK=false
```

> Quando `VITE_USE_MOCK=true`, os thunks retornam dados estáticos sem
> chamar a API — útil para desenvolvimento de UI sem backend disponível.

---

## 6. Camada de serviço — API

Arquivo: `src/services/nutritional/api.ts`

Todos os componentes do módulo devem consumir exclusivamente esta camada.
Nunca fazer chamadas Axios diretamente nos componentes.

```typescript
import api from '@services/api';  // instância centralizada do NoHarm

const BASE = '/nutritional';

/** Lista admissões ativas com scores calculados automaticamente pelo backend */
export const getPatients = (params?: { setor?: number; ala?: string }) =>
  api.get(`${BASE}/patients`, { params });

/** Persiste APACHE II e SOFA manualmente para pacientes de UTI */
export const saveNrsNut = (
  nratendimento: number,
  data: NrsNutPayload
) => api.put(`${BASE}/patients/${nratendimento}/nrs-nut`, data);

/** Salva diagnóstico GLIM */
export const saveGlim = (
  nratendimento: number,
  data: GlimPayload
) => api.put(`${BASE}/patients/${nratendimento}/glim`, data);

/** Registra avaliação clínica */
export const saveAval = (
  nratendimento: number,
  data: AvalPayload
) => api.post(`${BASE}/patients/${nratendimento}/avaliacoes`, data);

/** Lista histórico de avaliações */
export const getAvaliacoes = (nratendimento: number) =>
  api.get(`${BASE}/patients/${nratendimento}/avaliacoes?limit=10`);

/** Lista alertas ativos do paciente */
export const getAlertas = (nratendimento: number) =>
  api.get(`${BASE}/patients/${nratendimento}/alertas`);

/** Reconhece um alerta */
export const acknowledgeAlerta = (nratendimento: number, alertaId: number) =>
  api.post(`${BASE}/patients/${nratendimento}/alertas/${alertaId}/acknowledge`);
```

### Tipos principais

```typescript
export interface NrsNutPayload {
  apache_ii: number;  // 0–71 — somente UTI
  sofa: number;       // 0–24 — somente UTI
  // nrs_nut NÃO existe: componente A é automático via nutricional_nrs
}

export interface GlimPayload {
  fenotipos: string[];    // >= 1 obrigatório
  etiologias: string[];   // >= 1 obrigatório
  diagnostico: 'desnutricao_leve_moderada' | 'desnutricao_grave' | 'sem_desnutricao';
  observacao?: string;
}

export interface AvalPayload {
  conduta: string;
  prox_visita: '24h' | '48h' | 'semanal' | 'D7' | 'rotina';
  ingestao?: number;   // 0–100 (%)
  meta_kcal?: number;
  meta_prot?: number;
}
```

---

## 7. Estado global — Redux

### Slice principal

Arquivo: `src/store/slices/nutritionalSlice.ts`

```typescript
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import * as nutritionalApi from '@services/nutritional/api';

// ── Thunks ────────────────────────────────────────────────────────────────

export const fetchPatients = createAsyncThunk(
  'nutritional/fetchPatients',
  async (params?: { setor?: number; ala?: string }) => {
    const res = await nutritionalApi.getPatients(params);
    return res.data.data as Patient[];
  }
);

export const saveNrsNut = createAsyncThunk(
  'nutritional/saveNrsNut',
  async ({ id, payload }: { id: number; payload: NrsNutPayload }) => {
    const res = await nutritionalApi.saveNrsNut(id, payload);
    return { id, campo1: res.data.campo1 };
  }
);

export const saveGlim = createAsyncThunk(
  'nutritional/saveGlim',
  async ({ id, payload }: { id: number; payload: GlimPayload }) => {
    const res = await nutritionalApi.saveGlim(id, payload);
    return { id, glim: res.data.data };
  }
);

export const saveAval = createAsyncThunk(
  'nutritional/saveAval',
  async ({ id, payload }: { id: number; payload: AvalPayload }) => {
    const res = await nutritionalApi.saveAval(id, payload);
    return { id, avaliacao: res.data.data };
  }
);

export const acknowledgeAlerta = createAsyncThunk(
  'nutritional/acknowledgeAlerta',
  async ({ patientId, alertaId }: { patientId: number; alertaId: number }) => {
    await nutritionalApi.acknowledgeAlerta(patientId, alertaId);
    return { patientId, alertaId };
  }
);

// ── Estado ────────────────────────────────────────────────────────────────

interface NutritionalState {
  patients:    Patient[];
  loading:     boolean;
  error:       string | null;
  activeModal: { patientId: number; tab: string } | null;
}

const nutritionalSlice = createSlice({
  name: 'nutritional',
  initialState: {
    patients: [], loading: false, error: null, activeModal: null
  } as NutritionalState,
  reducers: {
    openModal(state, action) {
      state.activeModal = action.payload;  // { patientId, tab }
    },
    closeModal(state) {
      state.activeModal = null;
    },
    updatePatientCampo1(state, action) {
      const p = state.patients.find(p => p.id === action.payload.id);
      if (p) p.campo1 = action.payload.campo1;
    },
    updatePatientSev(state, action) {
      const p = state.patients.find(p => p.id === action.payload.id);
      if (p) p.sev = action.payload.sev;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchPatients.pending,   s => { s.loading = true; s.error = null; })
      .addCase(fetchPatients.fulfilled, (s, a) => { s.loading = false; s.patients = a.payload; })
      .addCase(fetchPatients.rejected,  (s, a) => { s.loading = false; s.error = a.error.message ?? 'Erro'; })
      .addCase(saveNrsNut.fulfilled, (s, a) => {
        const p = s.patients.find(p => p.id === a.payload.id);
        if (p) p.campo1 = a.payload.campo1;
      })
      .addCase(saveGlim.fulfilled, (s, a) => {
        const p = s.patients.find(p => p.id === a.payload.id);
        if (p) {
          p.glim_diag  = a.payload.glim.diagnostico;
          p.glim_fen   = a.payload.glim.fenotipos;
          p.glim_etiol = a.payload.glim.etiologias;
        }
      })
      .addCase(saveAval.fulfilled, (s, a) => {
        const p = s.patients.find(p => p.id === a.payload.id);
        if (p) { p.haval = 0; p.conduta = a.payload.avaliacao.conduta; }
      });
  },
});

export const { openModal, closeModal, updatePatientCampo1, updatePatientSev } =
  nutritionalSlice.actions;
export default nutritionalSlice.reducer;
```

### Interface Patient

```typescript
interface Patient {
  id:           number;
  leito:        string;
  ala:          string;
  fksetor:      number;
  nome_setor:   string;
  protocolo:    'MNUTRIC' | 'NRS2002';
  idade:        number;
  dias:         number;
  peso:         number | null;
  imc:          number | null;
  dieta:        string | null;
  npo:          number | null;
  alergia:      string | null;
  al_ok:        boolean;
  campo1:       Campo1 | null;
  glim_diag:    string | null;
  glim_fen:     string[];
  glim_etiol:   string[];
  inst:         Alerta[];
  conduta:      string | null;
  haval:        number | null;   // horas desde última avaliação (fonte: nutricional_avaliacao)
  freq_horas:   number | null;   // frequência da última avaliação em horas (ex: 24, 48)
  d7:           boolean;
  pri:          number;
  sev:          'cr' | 'al' | 'md' | 'bx';
  hist:         Avaliacao[];
}

interface Campo1 {
  protocolo:         'MNUTRIC' | 'NRS2002';
  mnutric_total:     number | null;
  mn_dims:           MnDims | null;
  mn_apache_manual:  boolean;
  mn_sofa_manual:    boolean;
  dados_incompletos: boolean;
  nrs_total:         number;
  nrs_dims:          NrsDims;
  nrs_completo:      boolean;
  classificacao:     'cr' | 'al' | 'md' | 'bx' | null;
  calculado_at:      string;
}
```

---

## 8. Componentes e páginas

### Dashboard — painel principal

Arquivo: `src/pages/Nutritional/Dashboard.tsx`

```typescript
const REFRESH_INTERVAL = 3 * 60 * 1000; // 3 minutos (alinhado ao job do backend)

export const NutritionalDashboard = () => {
  const dispatch = useDispatch();
  const { patients, loading, error } = useSelector(s => s.nutritional);

  useEffect(() => {
    dispatch(fetchPatients());
    const id = setInterval(() => dispatch(fetchPatients()), REFRESH_INTERVAL);
    return () => clearInterval(id);
  }, [dispatch]);

  if (loading && !patients.length) return <Spinner />;
  if (error) return <ErrorMessage message={error} />;
  return <PatientGrid patients={patients} />;
};
```

> O intervalo de polling é **3 minutos** — alinhado ao job de recálculo do backend.

### Event delegation — abertura de modal por tab

Os botões de ação nos cards usam `data-open` e `data-tab` como atributos.
Um único listener no container do painel intercepta todos os cliques:

```javascript
// No container do painel:
container.addEventListener('click', (e) => {
  const btn = e.target.closest('[data-open]');
  if (!btn) return;
  openModal(btn.dataset.open, btn.dataset.tab ?? 'resumo');
});

// Nos botões do card (data-open = nratendimento):
<button data-open={patient.id} data-tab="glim">GLIM</button>
<button data-open={patient.id} data-tab="avaliacao">Avaliar</button>
<button data-open={patient.id} data-tab="instabilidade">Alertas</button>
```

### Cores por classificação de severidade

| `sev` | Cor | Hex |
|---|---|---|
| `cr` | Vermelho | `#ef4444` |
| `al` | Laranja | `#f97316` |
| `md` | Amarelo | `#eab308` |
| `bx` | Verde | `#22c55e` |

### Cores por tipo de alerta (Campo 3)

| `tipo` | Cor |
|---|---|
| `lab` | Vermelho |
| `clin` | Laranja |
| `rx` | Roxo |

### ScoreBox

Componente de exibição do score com breakdown de dimensões:

```typescript
interface ScoreBoxProps {
  protocolo:     'MNUTRIC' | 'NRS2002';
  dims:          number[];    // valores de cada componente
  labels:        string[];    // nomes dos componentes
  total:         number;
  classificacao: 'cr' | 'al' | 'md' | 'bx' | null;
  completo:      boolean;     // false = badge "Score incompleto"
}
```

### ApacheSofaForm

Formulário exibido para pacientes UTI com `dados_incompletos = true`.
Envia exclusivamente `apache_ii` e `sofa` — **sem `nrs_nut`**.

```typescript
const handleSave = async () => {
  if (apache === '' || sofa === '') return;
  const result = await dispatch(saveNrsNut({
    id: patient.id,
    payload: { apache_ii: Number(apache), sofa: Number(sofa) },
  }));
  if (saveNrsNut.fulfilled.match(result)) {
    onSaved(result.payload.campo1);
  }
};
```

### Optimistic update — botão Reconhecer

```typescript
const handleReconhecer = async (patient: Patient, alertaId: number) => {
  // 1. Aplica optimistic update imediatamente
  dispatch(updatePatientSev({ id: patient.id, sev: 'ok' }));

  try {
    await dispatch(acknowledgeAlerta({
      patientId: patient.id,
      alertaId
    })).unwrap();
  } catch (err) {
    // 2. Reverte em caso de erro
    dispatch(updatePatientSev({ id: patient.id, sev: patient.sev }));
    toast.error('Erro ao reconhecer alerta. Tente novamente.');
  }
};
```

| Estado | Badge | Cor card |
|---|---|---|
| Alerta ativo | ⏳ Aguardando | Cor por `sev` |
| Reconhecido | ✓ Atendido | Verde |
| `dados_incompletos = true` | Botão bloqueado (tooltip) | Cor por `sev` |

### Validação client-side GLIM

```typescript
const useGlimValidacao = (fenotipos: string[], etiologias: string[]) => {
  const criteriosSuficientes = fenotipos.length >= 1 && etiologias.length >= 1;
  const resultado = criteriosSuficientes
    ? classificarGlim(fenotipos, etiologias)
    : null;
  return { criteriosSuficientes, resultado };
};
```

- Banner atualiza em tempo real conforme checkboxes marcados
- Botão Salvar desabilitado enquanto sem critérios suficientes ou sem graduação
- Erros 422 do backend exibidos inline (não em toast)
- Timeout de 5s na chamada → toast de erro sem travar a tab

---

## 9. Filas de prioridade

Arquivo: `src/store/selectors/nutritionalSelectors.ts`

```typescript
import { createSelector } from '@reduxjs/toolkit';

/** Fila 1 — Avaliar em 24h: sev crítico/alto + mais de 18h sem avaliação */
export const selectFila1 = createSelector(
  (s: RootState) => s.nutritional.patients,
  patients => patients.filter(p =>
    (p.sev === 'cr' || p.sev === 'al') && (p.haval ?? 0) > 18
  )
);

/**
 * Fila 2 — Reavaliar hoje: 80% do intervalo da última avaliação cumprido.
 * freq_horas vem do campo raiz do patient (não de campo1).
 * Fallback de 24h quando o paciente ainda não tem avaliação registrada.
 */
export const selectFila2 = createSelector(
  (s: RootState) => s.nutritional.patients,
  patients => patients.filter(p => {
    if (!p.haval) return false;
    const freq = p.freq_horas ?? 24;
    return p.haval >= freq * 0.8;
  })
);

/** Fila 5 — D7 pendente: D7 ativo vencendo em até 48h */
export const selectFila5 = createSelector(
  (s: RootState) => s.nutritional.patients,
  patients => patients.filter(p => p.d7 === true)
);
```

> **Atenção — pendência técnica conhecida:**
> - `haval` deve usar `nutricional_avaliacao.created_at` como fonte (Sprint 1
>   usou `nutricional_triagem.created_at` — fonte errada, corrigir no backend)
> - `freq_horas` deve ser retornado no payload do `GET /patients` (ausente na
>   Sprint 1 — subquery necessária no repository do backend)
> - `d7` está correto — filtra `dt_prevista <= now + 48h` com `concluido=false`

---

## 10. Testes

### Testes unitários (Jest + React Testing Library)

```bash
yarn test
```

Cobertura mínima exigida:

| Área | Mínimo |
|---|---|
| Seletores de fila (Fila 1, 2, 5) | 100% |
| Slice (pending, fulfilled, rejected) | 100% |
| Camada de serviço `api.ts` | 100% |
| Componentes de score e classificação | ≥ 80% |

Casos obrigatórios:

- `selectFila1`: paciente cr/al com haval > 18 → inclui; haval < 18 → exclui
- `selectFila2`: haval >= freq * 0.8 → inclui; freq_horas null → fallback 24h
- `selectFila5`: d7 = true → inclui; d7 = false → exclui
- `saveNrsNut`: payload sem `nrs_nut`; states pending/fulfilled/rejected
- `ScoreBox`: todas as classificações (cr/al/md/bx) + badge incompleto
- Optimistic update: verde imediato → revert em erro → 409 mensagem amigável
- Validação GLIM: sem fenotipo → botão desabilitado; 422 inline

### Testes E2E (Playwright)

```bash
yarn test:e2e
yarn test:e2e:ui    # interface visual
```

Fluxos obrigatórios:

- Login → painel → cards com cores corretas por classificação
- Clique em botão do card → modal abre na tab correta
- Preencher GLIM → salvar → fechar modal → card atualizado no painel
- Registrar avaliação → `haval` zerado no card (próximo polling)
- Reconhecer alerta → badge muda imediatamente (optimistic)
- Fila 1 / Fila 2 / Fila 5 com contagens corretas

---

## 11. Scripts disponíveis

| Comando | Descrição |
|---|---|
| `yarn start` | Servidor de desenvolvimento em `localhost:3000` |
| `yarn build` | Build de produção em `/build` |
| `yarn test` | Suite de testes unitários (Jest) |
| `yarn test:e2e` | Testes E2E (Playwright) |
| `yarn test:e2e:ui` | Playwright com interface visual |
| `yarn lint` | ESLint |

---

## 12. Convenções e padrões

### Git Flow

- `main` — branch principal (produção)
- `develop` — integração contínua
- `feature/US-FE-XX` — desenvolvimento de US

### Pull Requests

- Aprovação mínima: 1 AGES II + 1 AGES III
- Pipeline CI (lint + testes) verde
- SonarCloud Quality Gate `Passed`
- Code review automatizado via CodeRabbit

### Nomenclatura de arquivos

| Tipo | Padrão | Exemplo |
|---|---|---|
| Componente | `PascalCase.tsx` | `PatientCard.tsx` |
| Hook | `use + PascalCase.ts` | `useGlimValidacao.ts` |
| Serviço | `camelCase.ts` | `api.ts` |
| Seletor | `camelCase.ts` em `selectors/` | `nutritionalSelectors.ts` |
| Teste | `*.test.tsx` ou `*.spec.ts` | `PatientCard.test.tsx` |

### LGPD

- Nome do paciente (`nmpaciente`) **nunca exibido** — usar pseudônimo gerado localmente
- Alertas do Campo 3 exibidos sem o valor numérico do exame — apenas `tipo` e `descricao`
- Nenhum dado identificável persistido no localStorage ou sessionStorage

### Contrato com o backend

- `nrs_nut` **nunca enviado** ao backend — componente A é automático
- `saveNrsNut` envia exclusivamente `{ apache_ii, sofa }` — somente UTI
- `saveGlim` envia `prox_visita` (não `frequencia` — nomenclatura alinhada com o contrato REST)
- `freq_horas` e `haval` são campos **raiz** do objeto `Patient` — não pertencem ao objeto `campo1`