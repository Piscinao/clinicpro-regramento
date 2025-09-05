# CLAUDE.md - CLINIC PRO - SISTEMA DE GERENCIAMENTO PARA NUTRICIONISTAS E FISIOTERAPEUTAS

## VISÃO GERAL DO PROJETO
Este documento contém as regras arquiteturais e padrões completos para o projeto **Clinic Pro**. TODAS as modificações e integrações DEVEM seguir estes padrões.

---

## 🏗️ ESTRUTURA DO PROJETO

```
projeto-clinic-pro/
├── frontend/                 # Next.js 14 Frontend Application
│   └── clinicpro-front/     # Aplicação Frontend Principal
│       ├── src/
│       │   ├── app/         # Next.js App Router
│       │   ├── components/  # React Components
│       │   ├── contexts/    # React Contexts
│       │   ├── hooks/       # Custom React Hooks
│       │   ├── lib/         # Utilities and Types
│       │   └── services/    # API Services
├── backend/                 # Spring Boot 3.2 Kotlin Backend
│   └── src/main/kotlin/br/com/clinicpro/
│       ├── api/             # Controllers and Handlers
│       ├── application/     # DTOs and Services
│       ├── domain/          # Entities and Repositories
│       └── infra/           # Configuration and Security
├── docs/                    # Documentação do Sistema
│   ├── doc-new-features/    # Documentação de Features
│   ├── insights/            # Insights e Otimizações
│   ├── commits/             # Documentação de Commits
│   └── others/              # Documentação Diversa
└── CLAUDE.md               # Este arquivo
```

---

## 🎯 ARQUITETURA FRONTEND (Next.js 14)

### **STACK TECNOLÓGICA**
- **Framework**: Next.js 14 com App Router
- **Linguagem**: TypeScript 5.8.3
- **Estilização**: TailwindCSS + shadcn/ui components
- **Gerenciamento de Estado**: React Query (@tanstack/react-query)
- **Formulários**: React Hook Form + Zod validation
- **Cliente HTTP**: Cliente API customizado com fetch API
- **Autenticação**: JWT tokens com js-cookie

### **PADRÕES OBRIGATÓRIOS FRONTEND**

#### **1. ORGANIZAÇÃO DE ARQUIVOS**
```
src/
├── app/                     # NEXT.JS APP ROUTER APENAS
│   ├── (protected)/         # Grupo de rotas protegidas
│   ├── _core/               # Lógica de negócio principal
│   │   ├── entities/        # Entidades de domínio
│   │   ├── infra/           # Infraestrutura (API, HTTP)
│   │   └── services/        # Serviços de negócio
│   ├── login/               # Página pública de login
│   └── signup/              # Página pública de cadastro
├── components/              # Componentes UI reutilizáveis
│   ├── ui/                  # Componentes base shadcn/ui
│   └── [feature]/           # Componentes específicos por feature
├── contexts/                # React contexts
├── hooks/                   # Hooks customizados
└── lib/                     # Utilitários e helpers
```

#### **2. PADRÃO DO CLIENTE API** (OBRIGATÓRIO)
- **Base URL**: `http://localhost:8080` (configurável via environment)
- **Autenticação**: Bearer token no header Authorization
- **Endpoints**: SEMPRE usar prefixo `/api/v1/`
- **Tratamento de Erros**: Usar interface `ErroDTO` para erros padronizados

```typescript
// EXEMPLO: Padrão de função de serviço
export default async function buscarListaPacientes(
  numeroPagina: number, 
  tamanhoPagina: number, 
  // ... outros parâmetros
): Promise<ListagemPacientesDTO | ErroDTO> {
  const params = new URLSearchParams();
  // Construir parâmetros de consulta
  const url = `/pacientes${queryString ? `?${queryString}` : ''}`;
  return await apiRequest<ListagemPacientesDTO>(url);
}
```

#### **3. ARQUITETURA DE COMPONENTES**
- **Componentes UI**: Usar shadcn/ui como base, estender com variantes customizadas
- **Componentes de Negócio**: Colocar em diretórios por feature
- **Estilização**: Classes TailwindCSS, cores de marca Clinic Pro customizadas
- **Estado**: React Query para estado servidor, React Context para estado global cliente

#### **4. FLUXO DE AUTENTICAÇÃO**
- **Armazenamento de Token**: localStorage com fallback para js-cookie
- **Rotas Protegidas**: Usar middleware.ts para proteção de rotas
- **Redirecionamento de Login**: Redirecionamento automático para `/dashboard` após login
- **Validação de Token**: Validação server-side em cada requisição API

---

## 🚀 ARQUITETURA BACKEND (Spring Boot 3.2 Kotlin)

### **STACK TECNOLÓGICA**
- **Framework**: Spring Boot 3.2.0
- **Linguagem**: Kotlin 1.9.22
- **Banco de Dados**: PostgreSQL com JPA/Hibernate
- **Segurança**: Spring Security + JWT
- **Ferramenta de Build**: Gradle com Kotlin DSL

### **PADRÕES OBRIGATÓRIOS BACKEND**

#### **1. ESTRUTURA DE PACOTES** (ESTRITAMENTE APLICADA)
```
br.com.clinicpro/
├── api/                    # CONTROLLERS E EXCEPTION HANDLERS
│   ├── controller/         # Controladores REST
│   └── handler/           # Manipuladores de exceção global
├── application/           # CAMADA DE APLICAÇÃO
│   ├── dto/               # Data Transfer Objects + Mappers
│   ├── exception/         # Exceções de negócio
│   └── service/           # Serviços de negócio (um por operação)
├── domain/                # CAMADA DE DOMÍNIO
│   ├── enum/              # Enums do domínio
│   ├── model/             # Entidades JPA
│   └── repository/        # Repositórios Spring Data
└── infra/                 # CAMADA DE INFRAESTRUTURA
    ├── config/            # Classes de configuração
    ├── security/          # Configuração de segurança
    └── websocket/         # Configuração WebSocket
```

#### **2. PADRÃO DE CONTROLLER** (OBRIGATÓRIO)
```kotlin
@RestController
@RequestMapping("/api/v1/pacientes")
class PacienteController(
    private val criarPacienteService: CriarPacienteService,
    private val listarPacientesService: ListarPacientesService,
    // ... injetar TODOS os serviços necessários
) {
    
    @GetMapping
    fun listarPacientes(
        @RequestParam(required = false) nome: String?,
        @RequestParam(required = false) especialidade: Especialidade?,
        // ... outros parâmetros
        pageable: Pageable
    ): ResponseEntity<Page<PacienteResponseDto>> {
        val pacientes = listarPacientesService.execute(/* parâmetros */)
        return ResponseEntity.ok(pacientes)
    }
}
```

#### **3. PADRÃO DE SERVICE** (UMA CLASSE POR OPERAÇÃO)
- **Nomenclatura**: `[Acao][Entidade]Service` (ex: `CriarPacienteService`, `ListarPacientesService`)
- **Responsabilidade Única**: Cada serviço manipula UMA operação de negócio
- **Nome do Método**: Sempre `execute()` para operação principal

```kotlin
@Service
class CriarPacienteService(
    private val pacienteRepository: PacienteRepository,
    private val pacienteMapper: PacienteMapper
) {
    fun execute(pacienteRequestDto: PacienteRequestDto): PacienteResponseDto {
        // Lógica de negócio aqui
        val paciente = pacienteRepository.save(/* entidade */)
        return pacienteMapper.toResponseDto(paciente)
    }
}
```

#### **4. PADRÃO DE ENTIDADE**
- **Campos de Auditoria**: Usar classe base `AuditableEntity` para timestamps created/updated
- **Relacionamentos**: Usar anotações JPA apropriadas com lazy loading
- **Validação**: Anotações de validação Bean

#### **5. PADRÃO DTO E MAPPER**
- **Request DTOs**: Para dados de entrada com validação
- **Response DTOs**: Para dados de saída
- **Mappers**: Classes de mapper separadas para conversão entidade ↔ DTO

---

## 🔗 INTEGRAÇÃO FRONTEND-BACKEND

### **REGRAS DE COMUNICAÇÃO API**

#### **1. CONVENÇÕES DE ENDPOINT**
- **Base URL**: `/api/v1/`
- **Nomenclatura de Recursos**: Substantivos no plural (`/pacientes`, `/consultas`, `/planos`)
- **Métodos HTTP**: 
  - `GET` para recuperação
  - `POST` para criação
  - `PUT` para atualizações completas
  - `PATCH` para atualizações parciais/ações
  - `DELETE` para exclusão

#### **2. FORMATO DE REQUEST/RESPONSE**
```typescript
// Chamada de serviço frontend
const result = await apiRequest<PacienteResponseDto>('/pacientes/123');

// Response do controller backend
@GetMapping("/{id}")
fun buscarPacientePorId(@PathVariable id: Long): ResponseEntity<PacienteResponseDto> {
    val paciente = buscarPacientePorIdService.execute(id)
    return ResponseEntity.ok(paciente)
}
```

#### **3. TRATAMENTO DE ERROS**
- **Frontend**: Usar interface `ErroDTO` para respostas de erro padronizadas
- **Backend**: Manipulador de exceção global retorna formato de erro consistente
- **Códigos de Status HTTP**: Usar códigos apropriados (400, 401, 403, 404, 500)

#### **4. PAGINAÇÃO**
- **Frontend**: Usar parâmetros `page` e `size`
- **Backend**: Usar interface Spring Data `Pageable`
- **Response**: Retornar Spring `Page<T>` com metadados

#### **5. HEADERS DE AUTENTICAÇÃO**
```typescript
// Padrão de header frontend
const headers = {
  'Content-Type': 'application/json',
  'Authorization': `Bearer ${token}`
};
```

---

## 🛡️ CONFIGURAÇÃO DE SEGURANÇA

### **CONFIGURAÇÃO CORS** (CRÍTICO)
- **Origens Permitidas**: `http://localhost:3000`, `http://127.0.0.1:3000`
- **Métodos Permitidos**: Todos os métodos HTTP
- **Headers Permitidos**: Todos os headers (`*`)
- **Credenciais**: Habilitado (`allowCredentials: true`)

### **AUTENTICAÇÃO JWT**
- **Localização do Token**: `Authorization: Bearer <token>`
- **Armazenamento do Token**: localStorage no frontend
- **Validação do Token**: Todo endpoint protegido valida JWT
- **Endpoint de Login**: `/api/v1/auth/login` (público)
- **Registro**: `/api/v1/usuarios` (público)

---

## 🎨 PADRÕES UI/UX

### **BIBLIOTECA DE COMPONENTES**
- **Base**: Componentes shadcn/ui
- **Customização**: Estender com cores de marca Clinic Pro
- **Tema**: Suporte para modo light/dark
- **Cores**: 
  - Primary: `clinic-green` (#00A65A)
  - Secondary: `clinic-blue` (#3498DB)
  - Accent: `clinic-orange` (#F39C12)

### **DESIGN RESPONSIVO**
- **Mobile First**: Usar prefixos responsivos TailwindCSS
- **Breakpoints**: Seguir breakpoints padrão do TailwindCSS
- **Navegação**: Sidebar recolhível para mobile

---

## 📝 REGRAS DE DESENVOLVIMENTO

### **CONVENÇÕES DE NOMENCLATURA**
- **Arquivos**: kebab-case (`patient-card.tsx`, `buscar-pacientes.ts`)
- **Componentes**: PascalCase (`PatientCard`, `CreateAppointmentDialog`)
- **Variáveis**: camelCase (`userData`, `isLoading`)
- **Constantes**: SCREAMING_SNAKE_CASE (`API_BASE_URL`)

### **ORGANIZAÇÃO DE CÓDIGO**
- **Componentes**: Agrupar por feature, não por tipo
- **Serviços**: Um arquivo por operação
- **Tipos**: Definir interfaces próximas ao uso
- **Utilitários**: Colocar no diretório `/lib`

### **CHECKLIST DE INTEGRAÇÃO API**
Ao criar NOVOS endpoints ou modificar existentes:

1. ✅ **Backend**: Criar classe de serviço com método `execute()`
2. ✅ **Backend**: Criar método de controller com HTTP method apropriado
3. ✅ **Backend**: Usar ResponseEntity com status apropriado
4. ✅ **Frontend**: Criar função de serviço em `_core/services/`
5. ✅ **Frontend**: Usar funções de cliente API estabelecidas
6. ✅ **Frontend**: Tratar respostas de sucesso e erro
7. ✅ **Frontend**: Usar React Query para gerenciamento de estado
8. ✅ **Testes**: Testar APENAS funcionalidade frontend (ver regras de testes abaixo)

### **INTEGRAÇÃO WEBSOCKET**
- **Backend**: Usar Spring WebSocket com protocolo STOMP
- **Frontend**: Implementar com API WebSocket nativa
- **Autenticação**: Validar JWT no interceptor WebSocket
- **Tópicos**: Usar prefixo `/topic/` para mensagens broadcast

---

## 🧪 REGRAS DE TESTES E QUALIDADE

### **ESCOPO DE TESTES** (CRÍTICO)
- **Testes Backend**: ❌ **NÃO REQUERIDOS** - Backend é considerado estável e funcional
- **Testes Frontend**: ✅ **OBRIGATÓRIOS** - Deve testar funcionalidade frontend quando executando em desenvolvimento

### **PROCESSO DE TESTES FRONTEND**
1. **Monitoramento de Console**: Sempre verificar console do browser por erros durante desenvolvimento
2. **Correções ESLint**: Corrigir erros/avisos ESLint, mas com **ESFORÇO LIMITADO**:
   - ⏱️  **Limite de Tempo**: Máximo 5-10 minutos em correções ESLint
   - 🎯 **Prioridade**: Focar em funcionalidade crítica sobre linting perfeito
   - ✅ **Aceitável**: Deixar avisos menores ESLint se não afetam funcionalidade
   - ❌ **Evitar**: Não gastar tempo excessivo em issues formatação/estilo

### **CHECKLIST DE TESTES DE DESENVOLVIMENTO**
Ao implementar features frontend:

```bash
# 1. Iniciar servidor de desenvolvimento
cd frontend/clinicpro-front
npm run dev

# 2. Testar no browser
- ✅ Abrir console do browser (F12)
- ✅ Navegar pelas páginas/componentes afetados
- ✅ Testar cenários de sucesso
- ✅ Testar cenários de erro (se aplicável)
- ✅ Verificar erros/avisos no console

# 3. Verificação rápida ESLint (opcional)
npm run lint
# Corrigir apenas issues críticos, ignorar avisos menores
```

### **PRIORIDADES DE QUALIDADE** (Em ordem de importância)
1. 🔥 **Funcionalidade**: Feature funciona conforme esperado
2. 🛡️  **Segurança**: Nenhuma vulnerabilidade de segurança introduzida
3. 🔗 **Integração**: Comunicação API adequada com backend
4. ⚡ **Performance**: Nenhuma regressão de performance importante
5. 📏 **Estilo de Código**: Conformidade ESLint (menor prioridade)

### **QUANDO IGNORAR ESLINT**
Cenários aceitáveis para pular correções ESLint:
- ⏰ **Restrição de Tempo**: Quando correção levaria mais que 10 minutos
- 🎯 **Issues Menores**: Formatação, espaçamento ou preferências de estilo
- 🚫 **Falsos Positivos**: Regras ESLint que não se aplicam ao caso específico
- 🔥 **Feature Crítica**: Quando funcionalidade principal é mais importante

### **ESTRATÉGIA DE CORREÇÃO ESLINT**
```
🔧 ABORDAGEM DE CORREÇÃO RÁPIDA ESLINT:

1. ⚡ Vitórias rápidas (30 segundos cada):
   - Remover imports não utilizados
   - Adicionar dependências faltantes ao useEffect
   - Corrigir typos/formatação óbvios

2. 🎯 Esforço médio (2-3 minutos cada):
   - Corrigir issues de tipos de prop
   - Resolver erros de lógica óbvios
   - Adicionar key props faltantes

3. ❌ Pular se muito complexo:
   - Requisitos de refatoração complexa
   - Mudanças arquiteturais importantes
   - Issues de estilo não críticos
```

---

## 🧠 METODOLOGIA DE PLANEJAMENTO E RESOLUÇÃO DE PROBLEMAS

### **REGRA DE ULTRA-PLANEJAMENTO** (OBRIGATÓRIA)
Antes de implementar QUALQUER tarefa, feature ou correção, você DEVE seguir o processo **ULTRATHINK**:

#### **PASSO 1: ANÁLISE ULTRATHINK**
```
🧠 MODO ULTRATHINK ATIVADO

📋 ANÁLISE DE TAREFA:
- O que exatamente precisa ser feito?
- Quais componentes/arquivos serão afetados?
- Quais são os potenciais efeitos colaterais?

🔍 ESTADO ATUAL:
- Como o sistema funciona atualmente?
- Quais são os padrões/convenções existentes?
- Há implementações similares para referenciar?

🎯 ESTRATÉGIA DE IMPLEMENTAÇÃO:
- Mudanças frontend necessárias: [listar]
- Mudanças backend necessárias: [listar]  
- Mudanças de banco de dados necessárias: [listar]
- Pontos de integração: [listar]

⚠️  AVALIAÇÃO DE RISCOS:
- O que pode dar errado?
- Qual funcionalidade existente pode quebrar?
- Que testes são necessários?

🛤️  PLANO PASSO-A-PASSO:
1. [Passo 1 com arquivos/componentes específicos]
2. [Passo 2 com arquivos/componentes específicos]
3. [Passo 3 com arquivos/componentes específicos]
...

✅ CHECKLIST DE VERIFICAÇÃO:
- [ ] Segue padrões estabelecidos
- [ ] Mantém padrões de segurança
- [ ] Preserva funcionalidade existente
- [ ] Inclui tratamento de erros adequado
```

#### **PASSO 2: GERENCIAMENTO DINÂMICO DE TODO** (OBRIGATÓRIO)
Durante implementação, você DEVE continuamente criar e atualizar TODOs:

```
🔄 WORKFLOW CONTÍNUO DE TODO:

📝 REGRAS DE CRIAÇÃO DE TODO:
├── Criar TODOs iniciais do plano ULTRATHINK
├── Adicionar novos TODOs conforme descobertas emergem durante desenvolvimento
├── Quebrar TODOs grandes em itens menores e acionáveis
└── Atualizar status TODO em tempo real (pending → in_progress → completed)

⚡ ATUALIZAÇÕES TODO EM TEMPO REAL:
├── Marcar TODO como "in_progress" ANTES de começar trabalho
├── Marcar TODO como "completed" IMEDIATAMENTE após finalizar
├── Adicionar novos TODOs quando trabalho inesperado é descoberto
└── Nunca trabalhar em múltiplos TODOs simultaneamente

🎯 GRANULARIDADE TODO:
├── Cada TODO deve ser completável em 15-30 minutos
├── Se TODO demora mais, quebrar em TODOs menores
├── Incluir nomes específicos de arquivo/componente nas descrições TODO
└── Fazer TODOs acionáveis com critérios de conclusão claros
```

#### **PASSO 3: REFLEXÃO DE TAREFA** (OBRIGATÓRIA)
Após CADA conclusão de TODO, realizar reflexão imediata:

```
🤔 REFLEXÃO DE EFICÁCIA DE TAREFA:

✅ ANÁLISE DE CONCLUSÃO:
- A tarefa foi concluída conforme planejado? [Sim/Não + explicação]
- A implementação correspondeu ao design inicial? [Sim/Não + desvios]
- Houve descobertas inesperadas? [Listar descobertas]
- O que faria diferente? [Melhorias para próxima vez]

🔍 AVALIAÇÃO DE QUALIDADE:
- A solução segue padrões estabelecidos? [Sim/Não + detalhes]
- O código é mantível e legível? [Auto-avaliação]
- Há potenciais efeitos colaterais? [Avaliação de riscos]
- Integra adequadamente com código existente? [Verificação de integração]

📈 CAPTURA DE APRENDIZADO:
- Que novos padrões/abordagens foram usados? [Documentar aprendizados]
- Que problemas foram resolvidos? [Pares problema-solução]
- O que deve ser evitado no futuro? [Anti-padrões identificados]
- Que documentação precisa ser atualizada? [Lacunas de conhecimento]

🎯 OTIMIZAÇÃO DOS PRÓXIMOS PASSOS:
- Como o próximo TODO pode ser executado mais eficazmente?
- Que preparação é necessária para próxima tarefa?
- Há dependências que devem ser resolvidas primeiro?
- O plano restante deve ser ajustado baseado nos aprendizados?
```

#### **PASSO 4: IMPLEMENTAÇÃO**
Apenas APÓS completar análise ULTRATHINK E configurar gerenciamento TODO, prosseguir com implementação.

### **DOCUMENTAÇÃO DE CORREÇÃO DE ERROS** (OBRIGATÓRIA)
Toda correção de bug ou correção DEVE incluir explicação detalhada com este formato:

#### **TEMPLATE DE ANÁLISE DE CORREÇÃO**
```
🐛 RELATÓRIO DE CORREÇÃO DE ERRO

📍 IDENTIFICAÇÃO DO PROBLEMA:
- Descrição do Erro: [O que estava acontecendo]
- Sintomas: [Como o erro se manifestava]
- Componentes Afetados: [Quais partes do sistema]

🔍 ANÁLISE DE CAUSA RAIZ:
- Por que o erro ocorreu: [Explicação técnica]
- Issue do código original: [Mostrar código problemático se aplicável]
- Padrão/regra faltante que foi violado: [Referência a este documento]

🛠️  SOLUÇÃO IMPLEMENTADA:
- Mudanças feitas: [Modificações específicas]
- Nova estrutura de código: [Mostrar código corrigido se aplicável]
- Padrão/regra agora seguida: [Referência ao padrão estabelecido]

✅ POR QUE FUNCIONA AGORA:
- Explicação técnica de por que a correção resolve o issue
- Como previne erros similares no futuro
- Qual princípio arquitetural está agora adequadamente implementado

🧪 TESTES REALIZADOS:
- [ ] Caminho feliz testado
- [ ] Cenários de erro testados  
- [ ] Integração com features existentes verificada
- [ ] Nenhuma regressão em outros componentes

📚 LIÇÕES APRENDIDAS:
- O que evitar em situações similares
- Quais padrões priorizar
- Atualizações de documentação necessárias
```

#### **EXEMPLOS DE DOCUMENTAÇÃO DE CORREÇÃO ADEQUADA**

**Exemplo 1: Erro CORS**
```
🐛 RELATÓRIO DE CORREÇÃO DE ERRO

📍 PROBLEMA: Requisições frontend para backend falhando com erros CORS
🔍 CAUSA RAIZ: Backend CorsConfig estava faltando origem específica do frontend
🛠️  SOLUÇÃO: Adicionado http://localhost:3000 aos allowedOriginPatterns  
✅ POR QUE FUNCIONA: Browser agora recebe headers CORS adequados permitindo requisições cross-origin
```

**Exemplo 2: Erro de Autenticação**
```
🐛 RELATÓRIO DE CORREÇÃO DE ERRO

📍 PROBLEMA: Requisições API retornando 401 Unauthorized 
🔍 CAUSA RAIZ: Frontend não enviando header Authorization no formato correto
🛠️  SOLUÇÃO: Mudado header de 'Token ${token}' para 'Bearer ${token}'
✅ POR QUE FUNCIONA: Corresponde ao formato esperado de Bearer token do Spring Security
```

---

## 📋 PADRÃO DE DOCUMENTAÇÃO DE FEATURES

### **DOCUMENTAÇÃO DE FEATURES IMPORTANTES** (OBRIGATÓRIA)
Para QUALQUER nova feature com **impacto significativo de negócio**, você DEVE criar documentação abrangente seguindo este template:

#### **TEMPLATE DE DOCUMENTAÇÃO DE FEATURE**
```
# [NOME DA FEATURE] - DOCUMENTAÇÃO COMPLETA

## 📊 VISÃO GERAL DE NEGÓCIO
- **Nome da Feature**: [Nome da feature]
- **Impacto de Negócio**: [Classificação Alto/Médio/Baixo impacto]
- **Usuários Primários**: [Quem usará esta feature]
- **Valor de Negócio**: [Que problema de negócio resolve]

## 🎯 ANÁLISE DE REGRAS DE NEGÓCIO

### **Regras de Negócio Principais**
1. **Regra 1**: [Descrição da regra de negócio]
   - **Implementação Frontend**: [Que % tratado no frontend]
   - **Implementação Backend**: [Que % tratado no backend]
   - **Justificativa**: [Por que dividido desta forma]

2. **Regra 2**: [Descrição da regra de negócio]
   - **Implementação Frontend**: [Que % tratado no frontend]
   - **Implementação Backend**: [Que % tratado no backend]
   - **Justificativa**: [Por que dividido desta forma]

### **Distribuição da Lógica de Negócio**
- **Responsabilidades Frontend** (X%):
  - [Listar lógica de negócio específica tratada no frontend]
  - [Validações de UI, regras de experiência do usuário, etc.]
  
- **Responsabilidades Backend** (Y%):
  - [Listar lógica de negócio específica tratada no backend]
  - [Validação de dados, segurança, persistência, etc.]

## 🚀 IMPLEMENTAÇÃO TÉCNICA

### **Implementação Backend**
```kotlin
// Classes de serviço principais envolvidas
- [ServiceClass1]: [Propósito e responsabilidade]
- [ServiceClass2]: [Propósito e responsabilidade]
- [Controller]: [Endpoints e operações]
```

**Componentes Principais:**
- **Controllers**: [Listar controllers com endpoints]
- **Services**: [Listar classes de serviço com responsabilidades]
- **Entities**: [Listar entidades/modelos envolvidos]
- **Repositories**: [Listar repositórios e suas consultas]

**Mudanças de Banco de Dados:**
- [Listar mudanças de schema, novas tabelas, colunas, etc.]

### **Implementação Frontend**
```typescript
// Componentes principais e serviços envolvidos
- [Component1]: [Propósito e funcionalidade]
- [Service1]: [Responsabilidade de integração API]
- [Hook1]: [Responsabilidade de gerenciamento de estado]
```

**Componentes Principais:**
- **Páginas**: [Listar páginas/rotas afetadas]
- **Componentes**: [Listar componentes principais com seus papéis]
- **Serviços**: [Listar funções de serviço API]
- **Hooks**: [Listar hooks customizados para gerenciamento de estado]
- **Contexts**: [Listar novos contexts criados]

## 🔗 INTEGRAÇÃO FRONTEND-BACKEND

### **Endpoints API**
| Método | Endpoint | Propósito | Uso Frontend |
|--------|----------|-----------|--------------|
| GET | `/api/v1/[resource]` | [Descrição] | [Qual componente chama] |
| POST | `/api/v1/[resource]` | [Descrição] | [Qual componente chama] |
| PUT | `/api/v1/[resource]/{id}` | [Descrição] | [Qual componente chama] |

### **Fluxo de Dados**
1. **Ação do Usuário**: [O que usuário faz]
2. **Processamento Frontend**: [O que frontend valida/processa]
3. **Chamada API**: [Qual endpoint é chamado]
4. **Processamento Backend**: [O que backend valida/processa]
5. **Operação de Banco de Dados**: [O que é persistido/recuperado]
6. **Fluxo de Resposta**: [Como dados fluem de volta para usuário]

## ⚡ CONSIDERAÇÕES ESPECIAIS

### **Detalhes de Implementação Únicos**
- **Particularidade 1**: [Qualquer detalhe especial de implementação]
  - **Por quê**: [Razão para esta abordagem]
  - **Impacto**: [O que isso afeta]

- **Particularidade 2**: [Qualquer detalhe especial de implementação]
  - **Por quê**: [Razão para esta abordagem]
  - **Impacto**: [O que isso afeta]

### **Considerações de Performance**
- [Otimizações de performance implementadas]
- [Estratégias de cache utilizadas]
- [Otimizações de consulta de banco de dados]

### **Considerações de Segurança**
- [Requisitos de autenticação]
- [Regras de autorização]
- [Estratégias de validação de dados]

## 🧪 ESTRATÉGIA DE TESTES

### **Testes Frontend**
- **Caminho Feliz**: [Cenários principais testados]
- **Cenários de Erro**: [Casos de erro cobertos]
- **Interações do Usuário**: [Interações UI verificadas]

### **Testes de Integração**
- **Integração API**: [Como integração frontend-backend foi testada]
- **Validação de Dados**: [Como integridade de dados foi verificada]

## 📈 QUEBRA DA LÓGICA DE NEGÓCIO

### **Distribuição da Lógica Frontend vs Backend**
```
📊 DIVISÃO DA LÓGICA DE NEGÓCIO:

🎨 FRONTEND (X%):
├── Validação de Entrada do Usuário (X%)
├── Gerenciamento de Estado UI (X%)
├── Regras de Experiência do Usuário (X%)
└── Regras de Negócio Client-side (X%)

🔧 BACKEND (Y%):
├── Validação de Dados (X%)
├── Aplicação de Segurança (X%)
├── Aplicação de Regras de Negócio (X%)
├── Persistência de Dados (X%)
└── Lógica de Integração (X%)

TOTAL: 100%
```

### **Justificativa para Distribuição da Lógica**
- **Por que Frontend trata X%**: [Explicação das responsabilidades frontend]
- **Por que Backend trata Y%**: [Explicação das responsabilidades backend]
- **Razão de Segurança**: [Por que certas lógicas devem estar no backend]
- **Razão de UX**: [Por que certas lógicas devem estar no frontend]

## 🔍 IMPACTO ARQUITETURAL

### **Padrões Utilizados**
- [Listar padrões arquiteturais seguidos]
- [Novos padrões introduzidos]

### **Integração com Sistema Existente**
- [Como esta feature se integra com features existentes]
- [Dependências ou impactos em outros componentes]

## 📚 GUIA DE MANUTENÇÃO

### **Operações Comuns**
- [Como modificar a feature]
- [Onde adicionar nova funcionalidade relacionada]
- [O que verificar ao debuggar issues]

### **Melhorias Futuras**
- [Melhorias potenciais identificadas]
- [Considerações de débito técnico]

## 🎯 ANÁLISE ESTADO ATUAL VS ESTADO IDEAL

### **📍 IMPLEMENTAÇÃO ATUAL (AS-IS)**
```
🔍 AVALIAÇÃO DO ESTADO ATUAL:

📊 COMPLETUDE DA FUNCIONALIDADE:
├── Features Principais: [X%] Completo
├── Casos Extremos: [X%] Tratados
├── Tratamento de Erros: [X%] Coberto
└── Experiência do Usuário: [X%] Otimizado

🏗️ IMPLEMENTAÇÃO TÉCNICA:
├── Arquitetura Frontend: [Abordagem atual e limitações]
├── Arquitetura Backend: [Abordagem atual e limitações]
├── Design de Banco de Dados: [Schema atual e restrições]
└── Qualidade de Integração: [Design atual da API e issues]

⚡ MÉTRICAS DE PERFORMANCE:
├── Tempo de Resposta: [Performance atual]
├── Consultas de Banco de Dados: [Eficiência atual]
├── Carregamento Frontend: [Velocidade atual]
└── Uso de Memória: [Consumo atual]

🛡️ SEGURANÇA E CONFIABILIDADE:
├── Validação de Dados: [Nível atual de validação]
├── Recuperação de Erros: [Resiliência atual]
├── Medidas de Segurança: [Nível atual de proteção]
└── Monitoramento: [Observabilidade atual]
```

### **🚀 IMPLEMENTAÇÃO IDEAL (TO-BE)**
```
🎯 VISÃO DO ESTADO IDEAL:

📊 FUNCIONALIDADE APRIMORADA:
├── Features Principais: [100%] Completo com capacidades avançadas
├── Casos Extremos: [100%] Cobertura abrangente
├── Tratamento de Erros: [100%] Degradação graciosa
└── Experiência do Usuário: [100%] Intuitivo e eficiente

🏗️ ARQUITETURA MELHORADA:
├── Frontend: [Descrição da arquitetura ideal]
├── Backend: [Descrição da arquitetura ideal]
├── Banco de Dados: [Otimização ideal de schema]
└── Integração: [Design ideal de API]

⚡ PERFORMANCE OTIMIZADA:
├── Tempo de Resposta: [Metas de performance alvo]
├── Consultas de Banco de Dados: [Estratégias de otimização]
├── Carregamento Frontend: [Alvos de performance]
└── Uso de Memória: [Otimização de recursos]

🛡️ SEGURANÇA NÍVEL ENTERPRISE:
├── Validação de Dados: [Estratégia de validação abrangente]
├── Recuperação de Erros: [Mecanismos robustos de resiliência]
├── Medidas de Segurança: [Features avançadas de segurança]
└── Monitoramento: [Solução completa de observabilidade]
```

### **📈 ANÁLISE DE LACUNAS E ROADMAP DE MELHORIAS**

#### **🔴 MELHORIAS CRÍTICAS (Prioridade 1)**
1. **[Melhoria 1]**: 
   - **Issue Atual**: [O que está errado/faltando]
   - **Solução Ideal**: [O que deve ser implementado]
   - **Impacto de Negócio**: [Por que é crítico]
   - **Estimativa de Esforço**: [Tempo de desenvolvimento/complexidade]
   - **Dependências**: [O que precisa ser feito primeiro]

2. **[Melhoria 2]**:
   - **Issue Atual**: [O que está errado/faltando]
   - **Solução Ideal**: [O que deve ser implementado]
   - **Impacto de Negócio**: [Por que é crítico]
   - **Estimativa de Esforço**: [Tempo de desenvolvimento/complexidade]
   - **Dependências**: [O que precisa ser feito primeiro]

#### **🟡 MELHORIAS IMPORTANTES (Prioridade 2)**
1. **[Aprimoramento 1]**:
   - **Limitação Atual**: [O que pode ser melhor]
   - **Aprimoramento Proposto**: [O que deve ser adicionado/melhorado]
   - **Valor de Negócio**: [Benefícios da melhoria]
   - **Estimativa de Esforço**: [Tempo de desenvolvimento/complexidade]

2. **[Aprimoramento 2]**:
   - **Limitação Atual**: [O que pode ser melhor]
   - **Aprimoramento Proposto**: [O que deve ser adicionado/melhorado]
   - **Valor de Negócio**: [Benefícios da melhoria]
   - **Estimativa de Esforço**: [Tempo de desenvolvimento/complexidade]

#### **🟢 MELHORIAS DESEJÁVEIS (Prioridade 3)**
1. **[Nice-to-have 1]**:
   - **Estado Atual**: [O que funciona mas pode ser aprimorado]
   - **Visão Futura**: [O que seria ideal]
   - **Impacto no Usuário**: [Como usuários se beneficiariam]
   - **Ideias de Implementação**: [Abordagens potenciais]

### **🛠️ AVALIAÇÃO DE DÉBITO TÉCNICO**

#### **🔧 DÉBITO TÉCNICO IDENTIFICADO**
1. **[Item de Débito 1]**:
   - **Descrição**: [Que atalhos técnicos foram tomados]
   - **Impacto**: [Como afeta desenvolvimento/manutenção]
   - **Resolução Proposta**: [Como corrigir adequadamente]
   - **Esforço de Refatoração**: [Tempo/complexidade para resolver]

2. **[Item de Débito 2]**:
   - **Descrição**: [Que atalhos técnicos foram tomados]
   - **Impacto**: [Como afeta desenvolvimento/manutenção]
   - **Resolução Proposta**: [Como corrigir adequadamente]
   - **Esforço de Refatoração**: [Tempo/complexidade para resolver]

#### **🏗️ MELHORIAS ARQUITETURAIS**
- **Limitações da Arquitetura Atual**: [Que restrições existem]
- **Evolução Arquitetural Proposta**: [Como melhorar a estrutura]
- **Estratégia de Migração**: [Como fazer transição com segurança]
- **Avaliação de Riscos**: [O que pode dar errado durante melhoria]

### **📅 SUGESTÃO DE CRONOGRAMA DE MELHORIAS**

#### **🚀 FASE 1 (Imediato - 1-2 semanas)**
- [ ] [Correção crítica 1]
- [ ] [Correção crítica 2]
- [ ] [Melhoria de segurança 1]

#### **📈 FASE 2 (Curto prazo - 1-2 meses)**
- [ ] [Aprimoramento importante 1]
- [ ] [Otimização de performance 1]
- [ ] [Melhoria de experiência do usuário 1]

#### **🎯 FASE 3 (Médio prazo - 3-6 meses)**
- [ ] [Refatoração importante 1]
- [ ] [Melhoria arquitetural 1]
- [ ] [Feature avançada 1]

#### **🔮 FASE 4 (Longo prazo - 6+ meses)**
- [ ] [Aprimoramento revolucionário 1]
- [ ] [Integração com novos sistemas]
- [ ] [Analytics/monitoramento avançado]

### **💡 OPORTUNIDADES DE INOVAÇÃO**
- **Tecnologias Emergentes**: [Novas tech que poderiam beneficiar a feature]
- **Melhores Práticas da Indústria**: [O que outras empresas estão fazendo melhor]
- **Insights de Pesquisa com Usuários**: [O que usuários realmente querem]
- **Vantagens Competitivas**: [Como se diferenciar dos competidores]
```

#### **QUANDO CRIAR DOCUMENTAÇÃO DE FEATURE**
Criar esta documentação para features que atendam QUALQUER um destes critérios:
- ✅ **Nova funcionalidade de negócio principal** (ex: novas operações CRUD)
- ✅ **Lógica de negócio complexa** abrangendo múltiplos componentes
- ✅ **Integração com sistemas externos**
- ✅ **Mudanças significativas de schema de banco de dados**
- ✅ **Novos requisitos de autenticação/autorização**
- ✅ **Features afetando múltiplos papéis de usuário**
- ✅ **Funcionalidade crítica para performance**

#### **LOCALIZAÇÃO DA DOCUMENTAÇÃO**
- **Nomenclatura de Arquivo**: `FEATURE_[NOME_DA_FEATURE]_DOCUMENTATION.md`
- **Localização**: Diretório raiz do projeto
- **Exemplo**: `FEATURE_PLANO_NUTRICIONAL_DOCUMENTATION.md`

---

## 🚨 LEMBRETES CRÍTICOS

### **NUNCA QUEBRAR ESTAS REGRAS:**
1. **URLs de API**: SEMPRE usar prefixo `/api/v1/`
2. **Autenticação**: TODO endpoint protegido requer Bearer token
3. **Tratamento de Erros**: SEMPRE retornar formato `ErroDTO` para erros
4. **Padrão de Service**: UMA classe de serviço por operação de negócio
5. **CORS**: Frontend DEVE estar na lista de origens permitidas
6. **Estrutura de Pacotes**: NUNCA misturar responsabilidades de camadas

### **AO ADICIONAR NOVAS FEATURES:**
1. Seguir padrões existentes em features similares
2. Usar padrões estabelecidos de service e controller
3. Manter tratamento de erros consistente
4. Atualizar frontend E backend simultaneamente
5. Testar autenticação e autorização
6. Verificar configuração CORS para novos endpoints

---

## 💡 REGRAS ADICIONAIS DE DESENVOLVIMENTO E MELHORES PRÁTICAS

### **🔄 CONTROLE DE VERSÃO E PADRÕES DE COMMIT**

#### **CONVENÇÕES DE MENSAGEM DE COMMIT** (OBRIGATÓRIA)
Usar estes tipos específicos de commit **EM PORTUGUÊS BR**:
- **`feat:`** - Nova funcionalidade ou feature
  - Exemplo: `feat: adicionar funcionalidade de plano alimentar personalizado`
- **`fix:`** - Correções de bugs e problemas
  - Exemplo: `fix: corrigir cálculo de calorias em planos nutricionais`
- **`edit:`** - Mudanças de UI/UX, estilo, melhorias visuais
  - Exemplo: `edit: atualizar cores e espaçamento dos cards de paciente`
- **`refactor:`** - Melhorias na estrutura do código sem mudanças funcionais
  - Exemplo: `refactor: reorganizar estrutura da camada de serviços`
- **`docs:`** - Atualizações de documentação
  - Exemplo: `docs: adicionar documentação dos endpoints de API dos pacientes`
- **`style:`** - Formatação de código, pontos e vírgulas, etc.
  - Exemplo: `style: corrigir avisos do eslint nos componentes de consulta`
- **`test:`** - Adição ou atualização de testes
  - Exemplo: `test: adicionar testes de integração para criação de consultas`

#### **CRIAÇÃO AUTOMÁTICA DE COMMITS** (OBRIGATÓRIA)
Após completar QUALQUER implementação, imediatamente criar documentação de commit:

```bash
# 1. Adicionar arquivos modificados
git add [arquivos específicos que foram modificados]

# 2. Criar commit com mensagem apropriada EM PORTUGUÊS BR
git commit -m "[tipo]: [descrição clara do que foi alterado]"

# Exemplos de commits:
git add src/components/paciente/PacienteCard.tsx src/app/_core/services/paciente/
git commit -m "feat: adicionar funcionalidade de histórico médico do paciente"

git add src/components/ui/button.tsx
git commit -m "edit: atualizar efeitos de hover do botão primário"

git add backend/src/main/kotlin/br/com/clinicpro/api/controller/
git commit -m "fix: corrigir problema de CORS nos endpoints de consultas"
```

#### **TEMPLATE DE DOCUMENTAÇÃO DE COMMIT**
Após cada implementação, documentar o commit nas suas notas:

```
📝 DOCUMENTAÇÃO DE COMMIT:

🏷️  TIPO DE COMMIT: [feat/fix/edit/refactor/docs/style/test]
📋 DESCRIÇÃO: [O que foi implementado/alterado/corrigido]
📁 ARQUIVOS AFETADOS:
├── [arquivo1.tsx] - [o que mudou neste arquivo]
├── [arquivo2.kt] - [o que mudou neste arquivo]
└── [arquivo3.ts] - [o que mudou neste arquivo]

💡 MENSAGEM DE COMMIT:
git add [lista de arquivos]
git commit -m "[tipo]: [descrição]"

🔍 VERIFICAÇÃO:
- [ ] Todos os arquivos modificados incluídos no git add
- [ ] Mensagem de commit segue convenção
- [ ] Mudanças são logicamente agrupadas
- [ ] Nenhuma mudança não relacionada misturada
```

#### **MELHORES PRÁTICAS DE COMMIT**
- **Frequência**: Commit após cada item TODO completado
- **Granularidade**: Uma mudança lógica por commit
- **Agrupamento de Arquivos**: Incluir apenas arquivos relacionados no mesmo commit
- **Clareza da Mensagem**: Descrição deve explicar O QUE e POR QUÊ
- **Nomenclatura de Branch**: `feature/[nome-da-feature]` ou `fix/[descrição-do-issue]`

### **🔍 CHECKLIST DE AUTO-REVISÃO DE CÓDIGO**
Antes de considerar qualquer implementação completa:
- [ ] **Segurança**: Nenhum segredo hardcoded, validação de entrada adequada
- [ ] **Performance**: Nenhum gargalo de performance óbvio
- [ ] **Manutenibilidade**: Código é legível e bem estruturado
- [ ] **Integração**: Segue padrões estabelecidos da API
- [ ] **Tratamento de Erros**: Tratamento de erros gracioso implementado
- [ ] **Documentação**: Lógica complexa está documentada
- [ ] **Testes**: Funcionalidade frontend testada no console do browser

### **🚀 REGRAS DO SERVIDOR DE DESENVOLVIMENTO FRONTEND** (OBRIGATÓRIA)
Antes de QUALQUER compilação ou teste frontend:
1. **Verificar se aplicação já está rodando**: Sempre verificar se localhost:3000 já está servindo a aplicação
2. **Verificação de auto-reload**: O servidor de desenvolvimento recarrega automaticamente nas mudanças de arquivo
3. **Gerenciamento do servidor**:
   - Se servidor já está rodando: Continuar com instância existente
   - Se servidor precisa restart: Matar processo existente e executar `npm run dev`
   - Nunca executar múltiplos servidores de desenvolvimento simultaneamente

#### **Processo de Verificação do Servidor de Desenvolvimento**
```bash
# 1. Verificar se porta 3000 está em uso (aplicação rodando)
# 2. Se rodando: Continuar com desenvolvimento
# 3. Se não rodando: Iniciar servidor de desenvolvimento
cd frontend/clinicpro-front && npm run dev
```

### **📝 REGRAS DE DOCUMENTAÇÃO DE COMMITS** (OBRIGATÓRIA)
**IMPORTANTE**: Todos os comandos de commit devem ser usados APENAS para fins de documentação dentro da pasta `docs/commits/`. NÃO executar git commits reais.

#### **Workflow de Documentação de Commits**
1. **Apenas Documentar**: Criar arquivos de documentação de commit em `docs/commits/`
2. **Nenhuma Execução Git**: Nunca executar comandos `git add` ou `git commit` reais
3. **Formato de Documentação**: Usar template de documentação de commit apenas para manutenção de registros
4. **Localização de Arquivos**: Toda documentação de commit vai para `docs/commits/COMMIT_[DATE]_[TYPE]_[DESCRIPTION].md`

#### **Template de Documentação de Commit** (Atualizado)
Arquivo: `docs/commits/COMMIT_[YYYY-MM-DD]_[TYPE]_[SHORT_DESCRIPTION].md`

```markdown
# DOCUMENTAÇÃO DE COMMIT (NÃO EXECUTAR)

## 🎯 VISÃO GERAL DO COMMIT
- **Tipo**: [feat/fix/edit/refactor/docs/style/test]
- **Descrição**: [Breve descrição das mudanças]
- **Data**: [YYYY-MM-DD]
- **Status**: APENAS DOCUMENTAÇÃO - NÃO EXECUTAR

## 📁 ARQUIVOS QUE SERIAM COMMITADOS
- `caminho/para/arquivo1.tsx` - [Descrição das mudanças]
- `caminho/para/arquivo2.kt` - [Descrição das mudanças]

## 💻 COMANDOS DE COMMIT (APENAS DOCUMENTAÇÃO)
```bash
# Estes comandos são apenas para documentação
# NÃO EXECUTAR - APENAS PARA REFERÊNCIA
git add caminho/para/arquivo1.tsx caminho/para/arquivo2.kt
git commit -m "[tipo]: [descrição em português]"
```

## 📋 PROPÓSITO DA DOCUMENTAÇÃO
Este arquivo serve como registro das mudanças feitas e qual seria a mensagem de commit se executada pelo mantenedor do projeto.
```

### **📱 APLICAÇÃO DE DESIGN RESPONSIVO**
- **Mobile-First**: Sempre implementar layout mobile primeiro
- **Teste de Breakpoints**: Testar em mobile, tablet e desktop
- **Interações Touch**: Garantir targets de toque amigáveis ao mobile
- **Performance**: Otimizar para velocidades de rede mobile

### **🛡️ DESENVOLVIMENTO SECURITY-FIRST**
- **Validação de Input**: Validar TODOS os inputs do usuário no frontend e backend
- **Autenticação**: Nunca contornar verificações de auth, mesmo para debug
- **Dados Sensíveis**: Nunca logar ou expor informações sensíveis
- **CORS**: Manter configuração CORS restritiva mas funcional
- **Dependências**: Verificar regularmente vulnerabilidades de segurança

### **📊 MONITORAMENTO DE PERFORMANCE**
- **Tamanho do Bundle**: Monitorar crescimento do tamanho do bundle frontend
- **Tempos de Resposta da API**: Acompanhar performance de resposta backend
- **Consultas de Banco de Dados**: Evitar consultas N+1 e otimizar consultas lentas
- **Uso de Memória**: Monitorar vazamentos de memória em operações de longa duração

### **🔗 CONSISTÊNCIA DE INTEGRAÇÃO**
- **Versionamento de API**: Sempre usar endpoints de API versionados (`/api/v1/`)
- **Validação de Dados**: Implementar validação no frontend e backend
- **Mensagens de Erro**: Fornecer mensagens de erro consistentes e amigáveis ao usuário
- **Códigos de Status**: Usar códigos de status HTTP apropriados consistentemente

### **📋 MANUTENÇÃO DE DOCUMENTAÇÃO**
- **Comentários de Código**: Comentar lógica de negócio complexa e algoritmos
- **Documentação de API**: Manter documentação de endpoint atualizada
- **Atualizações de README**: Atualizar instruções de setup quando dependências mudam
- **Decisões Arquiteturais**: Documentar escolhas arquiteturais significativas

### **🚀 PRONTIDÃO PARA DEPLOYMENT**
- **Variáveis de Ambiente**: Usar configurações específicas por ambiente
- **Processo de Build**: Garantir que build seja bem-sucedido sem avisos
- **Migrações de Banco de Dados**: Planejar e testar mudanças de schema de banco de dados
- **Plano de Rollback**: Sempre ter estratégia de rollback para mudanças importantes

### **🎯 PRIORIDADES DE EXPERIÊNCIA DO USUÁRIO**
- **Estados de Carregamento**: Mostrar indicadores de carregamento para operações assíncronas
- **Estados de Erro**: Fornecer mensagens de erro claras e opções de recuperação
- **Acessibilidade**: Garantir navegação por teclado e suporte a screen reader
- **Aprimoramento Progressivo**: Garantir que funcionalidade principal funcione sem JavaScript

### **⚡ EFICIÊNCIA DE DESENVOLVIMENTO**
- **Hot Reloading**: Usar servidores de desenvolvimento para iteração rápida
- **Ferramentas de Debug**: Aproveitar dev tools do browser e debugging IDE
- **Snippets de Código**: Criar templates de código reutilizáveis para padrões comuns
- **Automação**: Automatizar tarefas repetitivas onde possível

---

## 📁 ESTRUTURA DE ORGANIZAÇÃO DE DOCUMENTAÇÃO

### **ESTRUTURA DE PASTA OBRIGATÓRIA**
Criar e manter esta estrutura exata de pasta na raiz do projeto:

```
projeto-clinic-pro/
├── docs/
│   ├── doc-new-features/          # Documentação de mini features
│   │   └── MINI_FEATURE_[DATE]_[FEATURE_NAME].md
│   ├── insights/                  # Insights de performance e otimização
│   │   └── INSIGHT_[DATE]_[AREA]_[TOPIC].md
│   ├── commits/                   # Comandos de commit prontos para executar
│   │   └── COMMIT_[DATE]_[TYPE]_[DESCRIPTION].md
│   └── others/                    # Documentação não-funcional
│       └── [arquivos diversos]
├── frontend/
│   └── FRONTEND_DOCUMENTATION.md  # Documentação específica do frontend
├── backend/
│   └── BACKEND_DOCUMENTATION.md   # Documentação específica do backend
└── CLAUDE.md
```

### **📋 DOCUMENTAÇÃO FRONTEND & BACKEND** (OBRIGATÓRIA)

#### **Arquivo de Documentação Frontend**
Arquivo: `frontend/FRONTEND_DOCUMENTATION.md`

**Atualizar este arquivo sempre que:**
- ✅ Novos componentes React são criados
- ✅ Novas integrações de API são implementadas
- ✅ Padrões UI/UX mudam
- ✅ Otimizações de performance são feitas
- ✅ Mudanças de autenticação/segurança
- ✅ Padrões de gerenciamento de estado evoluem

#### **Arquivo de Documentação Backend**
Arquivo: `backend/BACKEND_DOCUMENTATION.md`

**Atualizar este arquivo sempre que:**
- ✅ Novos endpoints de API são criados
- ✅ Schema de banco de dados muda
- ✅ Classes de serviço são adicionadas/modificadas
- ✅ Configurações de segurança mudam
- ✅ Otimizações de performance são implementadas
- ✅ Lógica de negócio evolui

### **🔧 DOCUMENTAÇÃO DE MINI FEATURE** (OBRIGATÓRIA)

#### **Quando Criar Documentação de Mini Feature**
Criar para QUALQUER integração de feature entre frontend e backend:
- ✅ Novas operações CRUD
- ✅ Implementações de endpoint de API
- ✅ Integrações componente-serviço
- ✅ Implementações WebSocket
- ✅ Fluxos de autenticação

#### **Template de Mini Feature**
Arquivo: `docs/doc-new-features/MINI_FEATURE_[YYYY-MM-DD]_[FEATURE_NAME].md`

```markdown
# MINI FEATURE: [NOME DA FEATURE]

## 🎯 VISÃO GERAL DA FEATURE
- **Feature**: [Breve descrição]
- **Tipo**: [CRUD/Integration/Enhancement/Fix]
- **Impacto**: [Frontend/Backend/Both]
- **Data**: [YYYY-MM-DD]

## 🔗 INTEGRAÇÃO FRONTEND-BACKEND

### Implementação Frontend
- **Componentes**: [Listar componentes criados/modificados]
- **Serviços**: [Listar funções de serviço]
- **Chamadas API**: [Listar endpoints de API usados]
- **Gerenciamento de Estado**: [Como estado é gerenciado]

### Implementação Backend
- **Controllers**: [Listar controllers envolvidos]
- **Services**: [Listar classes de serviço]
- **Endpoints**: [Listar endpoints novos/modificados]
- **Banco de Dados**: [Mudanças de schema]

## 📊 FLUXO DE INTEGRAÇÃO
1. **Ação do Usuário**: [O que dispara a feature]
2. **Processamento Frontend**: [O que frontend faz]
3. **Chamada API**: [Qual endpoint é chamado]
4. **Processamento Backend**: [O que backend faz]
5. **Operação de Banco de Dados**: [O que é armazenado/recuperado]
6. **Resposta**: [Como dados fluem de volta]

## 🧪 TESTES REALIZADOS
- [ ] Funcionalidade frontend testada
- [ ] Integração API verificada
- [ ] Cenários de erro tratados
- [ ] Performance aceitável

## 🔍 NOTAS DE INTEGRAÇÃO
- **Desafios**: [Desafios de integração]
- **Soluções**: [Como desafios foram resolvidos]
- **Performance**: [Considerações de performance]
- **Segurança**: [Medidas de segurança implementadas]
```

### **💡 DOCUMENTAÇÃO DE INSIGHTS** (OBRIGATÓRIA)

#### **Quando Criar Insights**
Criar insights ao identificar oportunidades de otimização:
- ✅ Ideias de melhoria de performance
- ✅ Melhores abordagens arquiteturais
- ✅ Comparação com melhores práticas da indústria
- ✅ Sugestões de otimização de outras aplicações
- ✅ **OPORTUNIDADES DE MELHORIA DE CÓDIGO** (OBRIGATÓRIA)
  - Ao analisar código frontend/backend e identificar melhores abordagens
  - Sugestões de refatoração para implementações existentes
  - Otimizações de performance na base de código atual
  - Melhorias de segurança necessárias
  - Aprimoramentos de manutenibilidade de código

#### **Template de Insights**
Arquivo: `docs/insights/INSIGHT_[YYYY-MM-DD]_[AREA]_[TOPIC].md`

```markdown
# INSIGHT: OTIMIZAÇÃO DE [TÓPICO]

## 🎯 ÁREA DE FOCO
- **Categoria**: [Performance/Architecture/UX/Security]
- **Função Atual**: [A que função/feature isto se relaciona]
- **Prioridade**: [High/Medium/Low]
- **Data**: [YYYY-MM-DD]

## 📊 ANÁLISE DO ESTADO ATUAL
### Nossa Implementação Atual
- **Abordagem**: [Como fazemos atualmente]
- **Performance**: [Métricas de performance atuais]
- **Limitações**: [Pontos de dor atuais]
- **Exemplo de Código**:
```[linguagem]
// Implementação atual
[snippet de código]
```

## 🚀 OPORTUNIDADES DE OTIMIZAÇÃO

### Melhores Práticas da Indústria
**Exemplo 1: [Nome da Empresa/Framework]**
- **Abordagem Deles**: [Como eles resolvem]
- **Ganho de Performance**: [O que eles conseguem]
- **Implementação**: [Como eles implementam]

**Exemplo 2: [Nome da Empresa/Framework]**
- **Abordagem Deles**: [Como eles resolvem]
- **Ganho de Performance**: [O que eles conseguem]
- **Implementação**: [Como eles implementam]

### Otimização Proposta
- **Nova Abordagem**: [O que podemos fazer em vez disso]
- **Performance Esperada**: [Estimativa de melhoria de performance]
- **Implementação**: [Como implementar]
- **Exemplo de Código**:
```[linguagem]
// Implementação otimizada
[snippet de código melhorado]
```

## 📈 COMPARAÇÃO DE PERFORMANCE

| Métrica | Atual | Otimizado | Melhoria |
|---------|-------|-----------|----------|
| Tempo de Resposta | [atual] | [alvo] | [% melhoria] |
| Uso de Memória | [atual] | [alvo] | [% melhoria] |
| Consultas de BD | [atual] | [alvo] | [% melhoria] |
| Tamanho do Bundle | [atual] | [alvo] | [% melhoria] |

## 🏢 EXEMPLOS DO MUNDO REAL

### Caso de Estudo 1: [Nome da Empresa]
- **Problema**: [O que enfrentaram]
- **Solução**: [Como resolveram]
- **Resultados**: [O que conseguiram]
- **Lição**: [O que podemos aprender]

### Caso de Estudo 2: [Nome da Empresa]
- **Problema**: [O que enfrentaram]
- **Solução**: [Como resolveram]
- **Resultados**: [O que conseguiram]
- **Lição**: [O que podemos aprender]

## 🛠️ ROADMAP DE IMPLEMENTAÇÃO
### Fase 1: Pesquisa & Planejamento
- [ ] [Tarefa específica de pesquisa]
- [ ] [Prova de conceito]

### Fase 2: Implementação
- [ ] [Passo de implementação 1]
- [ ] [Passo de implementação 2]

### Fase 3: Testes & Otimização
- [ ] [Testes de performance]
- [ ] [Ajuste fino de otimização]

## 🎯 CRITÉRIOS DE SUCESSO
- [ ] [Resultado mensurável 1]
- [ ] [Resultado mensurável 2]
- [ ] [Alvo de performance alcançado]
- [ ] [Experiência do usuário melhorada]

## 🔗 REFERÊNCIAS
- [Link para artigo/documentação 1]
- [Link para artigo/documentação 2]
- [Link para caso de estudo 1]
```

### **📝 REGRA DE DOCUMENTAÇÃO DE COMMITS** (OBRIGATÓRIA)

#### **Quando Criar Documentação de Commits**
Criar documentação de commit para QUALQUER mudança significativa:
- ✅ Nova funcionalidade (`feat:`)
- ✅ Correções de bugs (`fix:`)
- ✅ Mudanças de UI (`edit:`)
- ✅ Refatoração (`refactor:`)

#### **Template de Documentação de Commit**
Arquivo: `docs/commits/COMMIT_[YYYY-MM-DD]_[TYPE]_[SHORT_DESCRIPTION].md`

```markdown
# COMMIT PRONTO PARA EXECUTAR

## 🎯 VISÃO GERAL DO COMMIT
- **Tipo**: [feat/fix/edit/refactor/docs/style/test]
- **Descrição**: [Breve descrição das mudanças]
- **Data**: [YYYY-MM-DD]
- **Impacto**: [Frontend/Backend/Both]

## 📁 ARQUIVOS PARA COMMIT
Listar todos os arquivos que devem ser incluídos neste commit:
- `caminho/para/arquivo1.tsx` - [Descrição das mudanças]
- `caminho/para/arquivo2.kt` - [Descrição das mudanças]
- `caminho/para/arquivo3.ts` - [Descrição das mudanças]

## 💻 COMANDOS GIT PRONTOS PARA EXECUTAR

### Adicionar Arquivos
```bash
git add caminho/para/arquivo1.tsx
git add caminho/para/arquivo2.kt
git add caminho/para/arquivo3.ts
```

### Mensagem de Commit
```bash
git commit -m "[tipo]: [descrição clara em português do que foi implementado/alterado/corrigido]"
```

### Comando Completo (Copiar & Colar Pronto)
```bash
git add caminho/para/arquivo1.tsx caminho/para/arquivo2.kt caminho/para/arquivo3.ts && git commit -m "[tipo]: [descrição em português]"
```

## 🔍 CHECKLIST DE VERIFICAÇÃO
- [ ] Todos os arquivos modificados incluídos
- [ ] Mensagem de commit segue convenção
- [ ] Mudanças são logicamente agrupadas
- [ ] Nenhuma mudança não relacionada misturada
- [ ] Arquivos compilam/fazem build com sucesso
- [ ] Funcionalidade básica testada

## 📝 DETALHES DO COMMIT
- **Mudanças Frontend**: [Resumo das modificações frontend]
- **Mudanças Backend**: [Resumo das modificações backend]
- **Integração**: [Como frontend e backend trabalham juntos]
- **Testes**: [Que testes foram realizados]

## 🔗 ATUALIZAÇÕES DE DOCUMENTAÇÃO
- [ ] Documentação frontend atualizada (se necessário)
- [ ] Documentação backend atualizada (se necessário)
- [ ] Documentação de mini feature criada (se necessário)
- [ ] Documentação de insights criada (se aplicável)
```

### **🗂️ DOCUMENTAÇÃO DE OUTROS ARQUIVOS** (OBRIGATÓRIA)

#### **Quando Salvar na Pasta Others**
Salvar em `docs/others/` qualquer documentação que não se encaixe nas categorias principais:
- ✅ Notas de pesquisa
- ✅ Notas de reunião
- ✅ Análises temporárias
- ✅ Referências de documentação externa
- ✅ Ideias experimentais
- ✅ Documentação legada
- ✅ Notas de integração de terceiros

### **🔍 INSIGHTS DE ANÁLISE DE CÓDIGO** (OBRIGATÓRIA)

#### **Template de Insights de Análise de Código**
Arquivo: `docs/insights/INSIGHT_[YYYY-MM-DD]_CODE_[COMPONENT]_IMPROVEMENTS.md`

```markdown
# INSIGHT: MELHORIAS DE CÓDIGO - [NOME DO COMPONENTE]

## 🎯 ÁREA DE FOCO
- **Categoria**: Qualidade de Código/Performance/Segurança/Manutenibilidade
- **Função Atual**: [A que parte do sistema isto se relaciona]
- **Prioridade**: [Alta/Média/Baixa baseado no impacto]
- **Data**: [YYYY-MM-DD]

## 📊 ANÁLISE DE CÓDIGO ATUAL
### O Que Encontramos
- **Localização do Arquivo**: [Caminho para o(s) arquivo(s)]
- **Implementação Atual**: [Descrição da abordagem atual]
- **Issues Identificados**: [Problemas específicos ou ineficiências]
- **Exemplo de Código**:
```[linguagem]
// Implementação atual
[código real do projeto]
```

## 🚀 MELHORIAS PROPOSTAS

### Oportunidades de Otimização
**Melhor Abordagem**: [Descrição da abordagem melhorada]
- **Ganho de Performance**: [Melhoria de performance esperada]
- **Manutenibilidade**: [Como melhora manutenibilidade do código]
- **Segurança**: [Melhorias de segurança]

### Implementação Melhorada
```[linguagem]
// Implementação proposta
[exemplo de código melhorado]
```

## 📈 AVALIAÇÃO DE IMPACTO
### Benefícios
- **Performance**: [Melhorias de performance]
- **Qualidade de Código**: [Melhorias de qualidade]
- **Manutenibilidade**: [Benefícios de manutenção]
- **Segurança**: [Benefícios de segurança]

### Esforço de Implementação
- **Complexidade**: [Baixa/Média/Alta]
- **Estimativa de Tempo**: [Horas/Dias necessários]
- **Nível de Risco**: [Baixo/Médio/Alto]
- **Dependências**: [O que precisa ser mudado]

## 🏢 COMPARAÇÃO COM MELHORES PRÁTICAS
### Padrões da Indústria
- **Melhores Práticas React/Next.js**: [Se frontend]
- **Melhores Práticas Spring Boot**: [Se backend]
- **Padrões de Performance**: [Recomendações de performance]
- **Padrões de Segurança**: [Recomendações de segurança]

## 🛠️ PLANO DE IMPLEMENTAÇÃO
### Refatoração Passo-a-passo
1. **Passo 1**: [Passo específico de refatoração]
2. **Passo 2**: [Passo específico de refatoração]
3. **Passo 3**: [Passo específico de refatoração]

### Estratégia de Testes
- [ ] [Testes unitários necessários]
- [ ] [Testes de integração necessários]
- [ ] [Testes de performance necessários]

## 🎯 CRITÉRIOS DE SUCESSO
- [ ] [Melhoria mensurável 1]
- [ ] [Melhoria mensurável 2]
- [ ] [Métrica de qualidade de código melhorada]
```

### **📋 RESUMO DO WORKFLOW DE DOCUMENTAÇÃO**

#### **Para Cada Sessão de Desenvolvimento:**
1. **Início**: Revisar documentação atual frontend/backend
2. **Durante Desenvolvimento**:
   - Criar docs de mini feature para integrações
   - Notar oportunidades de otimização para insights
   - **Analisar qualidade de código** e criar insights de melhoria
   - Preparar documentação de commit quando pronto
3. **Final da Sessão**:
   - Atualizar documentação frontend/backend
   - Criar/atualizar documentação de mini feature
   - Criar documentação de insights (se aplicável)
   - **Criar insights de melhoria de código** (se issues encontrados)
   - Executar commits com documentação adequada

#### **Revisão Semanal de Documentação:**
1. ✅ Revisar e organizar toda documentação
2. ✅ Atualizar documentação principal frontend/backend
3. ✅ Consolidar insights para planejamento
4. ✅ Arquivar documentação antiga para pasta others
5. ✅ Planejar melhorias baseadas nos insights coletados

### **🐛 REGRA DE DOCUMENTAÇÃO DE CORREÇÃO** (OBRIGATÓRIA)

#### **Quando Criar Documentação de Correção**
Criar documentação de correção para:
- ✅ QUALQUER correção de bug ou resolução de erro
- ✅ Issues críticos do sistema
- ✅ Vulnerabilidades de segurança
- ✅ Problemas de performance

#### **Template de Documentação de Correção**
Arquivo: `docs/corrections/CORRECTION_[YYYY-MM-DD]_[ISSUE_NAME].md`

```markdown
# DOCUMENTAÇÃO DE CORREÇÃO - [NOME DO ISSUE]

## 🐛 IDENTIFICAÇÃO DO PROBLEMA
- **Nome do Issue**: [Descrição clara do problema]
- **Severidade**: [Crítico/Alto/Médio/Baixo]
- **Data da Descoberta**: [Quando foi encontrado]
- **Repórter**: [Quem encontrou]
- **Sistemas Afetados**: [Frontend/Backend/Database/All]

## 📍 SINTOMAS
- [Como o erro se manifestava]
- [Descrição do impacto no usuário]
- [Descrição do comportamento do sistema]

## 🔍 ANÁLISE DE CAUSA RAIZ
- **Causa Primária**: [Explicação técnica da causa raiz]
- **Fatores Contribuintes**: [O que tornou isso possível]
- **Localização do Código**: [Arquivos/linhas específicos onde issue existia]
- **Violação de Padrão**: [Qual regra do CLAUDE.md foi violada]

## 🛠️ SOLUÇÃO IMPLEMENTADA
### Mudanças de Código
```[linguagem]
// Antes (código problemático)
[snippet de código antigo]

// Depois (código corrigido)
[snippet de código novo]
```

### Mudanças de Configuração
- [Mudanças em arquivos de config]
- [Atualizações de variáveis de ambiente]
- [Modificações de schema de banco de dados]

## ✅ POR QUE FUNCIONA AGORA
- **Explicação Técnica**: [Por que a correção resolve o issue]
- **Mecanismo de Prevenção**: [Como previne recorrência]
- **Validação**: [Como sabemos que está corrigido]

## 🧪 TESTES REALIZADOS
- [ ] Reprodução do issue confirmada corrigida
- [ ] Testes de regressão concluídos
- [ ] Casos extremos testados
- [ ] Impacto na performance avaliado

## 📚 LIÇÕES APRENDIDAS
- **Categoria da Causa Raiz**: [Validação de input/Erro de lógica/Issue de integração/etc.]
- **Estratégia de Prevenção**: [Como evitar no futuro]
- **Foco de Code Review**: [O que verificar em revisões]
- **Atualizações de Documentação**: [Que docs precisam atualizar]

## 🔗 COMMITS RELACIONADOS
- Commit corrigindo o issue: [hash do commit e mensagem]
- Commits de features relacionadas: [se aplicável]

## 🎯 AÇÕES DE FOLLOW-UP
- [ ] Atualizar regras CLAUDE.md (se necessário)
- [ ] Criar sugestões de melhoria
- [ ] Atualizar documentação global
- [ ] Compartilhamento de conhecimento da equipe
```

### **💡 REGRA DE DOCUMENTAÇÃO DE MELHORIA** (OBRIGATÓRIA)

#### **Quando Criar Documentação de Melhoria**
Criar documentação de melhoria quando:
- ✅ Identificar aprimoramentos potenciais durante desenvolvimento
- ✅ Descobrir melhores abordagens para soluções existentes
- ✅ Notar oportunidades de otimização de performance
- ✅ Planejar itens de roadmap futuro

#### **Template de Documentação de Melhoria**
Arquivo: `docs/improvements/IMPROVEMENT_[YYYY-MM-DD]_[FEATURE_NAME].md`

```markdown
# SUGESTÃO DE MELHORIA - [NOME DA FEATURE/ÁREA]

## 💡 VISÃO GERAL DA MELHORIA
- **Área**: [Frontend/Backend/Database/Integration/UX]
- **Prioridade**: [Crítica/Alta/Média/Baixa]
- **Estimativa de Esforço**: [Pequeno/Médio/Grande/Épico]
- **Sugerido Por**: [Desenvolvedor/Feedback do usuário/Análise]

## 📊 ANÁLISE DO ESTADO ATUAL
### O Que Existe Hoje
- [Descrição da implementação atual]
- [Limitações/pontos de dor atuais]
- [Métricas/issues de performance]

### Estrutura de Código Atual
```[linguagem]
// Abordagem atual
[snippets de código relevantes]
```

## 🚀 MELHORIA PROPOSTA
### Visão
- [Como seria a versão melhorada]
- [Benefícios para usuários/desenvolvedores/sistema]
- [Critérios de sucesso]

### Abordagem Técnica
```[linguagem]
// Abordagem proposta
[estrutura de código melhorada]
```

## 📈 AVALIAÇÃO DE IMPACTO
### Benefícios
- **Experiência do Usuário**: [Como usuários se beneficiam]
- **Experiência do Desenvolvedor**: [Como desenvolvedores se beneficiam]
- **Performance**: [Melhorias de performance]
- **Manutenibilidade**: [Melhorias de qualidade de código]

### Custos
- **Tempo de Desenvolvimento**: [Esforço estimado]
- **Avaliação de Riscos**: [O que pode dar errado]
- **Dependências**: [O que precisa ser feito primeiro]

## 🛠️ PLANO DE IMPLEMENTAÇÃO
### Fase 1: [Curto prazo]
- [ ] [Tarefa específica 1]
- [ ] [Tarefa específica 2]

### Fase 2: [Médio prazo]
- [ ] [Tarefa específica 3]
- [ ] [Tarefa específica 4]

### Fase 3: [Longo prazo]
- [ ] [Tarefa específica 5]
- [ ] [Tarefa específica 6]

## 🔍 ALTERNATIVAS CONSIDERADAS
1. **Alternativa 1**: [Descrição e por que não foi escolhida]
2. **Alternativa 2**: [Descrição e por que não foi escolhida]

## 📋 CRITÉRIOS DE ACEITAÇÃO
- [ ] [Resultado mensurável específico 1]
- [ ] [Resultado mensurável específico 2]
- [ ] [Alvo de performance alcançado]
- [ ] [Métrica de satisfação do usuário]

## 🔗 DOCUMENTAÇÃO RELACIONADA
- Documentação de feature: [links]
- Documentação de correção: [se corrigindo issues]
- Documentação de commit: [commits relacionados]
```

### **📖 REGRA DE DOCUMENTAÇÃO GLOBAL** (OBRIGATÓRIA)

#### **Arquivo de Documentação Global**
Arquivo: `docs/application/GLOBAL_DOCUMENTATION.md`

Este arquivo DEVE ser atualizado sempre que:
- ✅ Novas features importantes são adicionadas
- ✅ Decisões arquiteturais são tomadas
- ✅ Padrões de desenvolvimento mudam
- ✅ Abordagens de integração evoluem
- ✅ Medidas de segurança são atualizadas

#### **Template de Documentação Global**
```markdown
# CLINIC PRO - DOCUMENTAÇÃO GLOBAL DA APLICAÇÃO

## 📊 VISÃO GERAL DA APLICAÇÃO
- **Nome da Aplicação**: Clinic Pro - Sistema de Gerenciamento para Nutricionistas e Fisioterapeutas
- **Versão**: [Versão atual]
- **Última Atualização**: [Data]
- **Mantenedor**: [Equipe/Indivíduo]

## 🏗️ ARQUITETURA DO SISTEMA
[Manter esta seção sempre atual com arquitetura mais recente]

## 🚀 FEATURES PRINCIPAIS
### [Nome da Feature 1]
- **Descrição**: [O que faz]
- **Data de Implementação**: [Quando adicionada]
- **Documentação**: [Link para docs da feature]
- **Status**: [Ativa/Depreciada/Em Desenvolvimento]

### [Nome da Feature 2]
- **Descrição**: [O que faz]
- **Data de Implementação**: [Quando adicionada]
- **Documentação**: [Link para docs da feature]
- **Status**: [Ativa/Depreciada/Em Desenvolvimento]

## 🔧 PADRÕES DE DESENVOLVIMENTO
[Documentar padrões atuais sendo usados]

## 🛡️ MEDIDAS DE SEGURANÇA
[Implementações de segurança atuais]

## 📈 MÉTRICAS DE PERFORMANCE
[Benchmarks de performance atuais]

## 🐛 ISSUES CONHECIDOS
[Limitações/issues conhecidos atuais]

## 🎯 ROADMAP FUTURO
[Planos futuros de alto nível]

## 📚 RECURSOS PARA DESENVOLVEDOR
- CLAUDE.md: [Link para regras arquiteturais]
- Documentação de Features: [Links para docs/features/]
- Referência de API: [Link para docs de API]
- Histórico de Correções: [Links para docs/corrections/]
```

### **🔄 WORKFLOW DE MANUTENÇÃO DE DOCUMENTAÇÃO**

#### **Após Cada Sessão de Desenvolvimento**
1. ✅ Criar documentação de commit (se mudanças significativas)
2. ✅ Criar documentação de correção (se corrigindo bugs)
3. ✅ Atualizar documentação global (se arquitetura/features mudaram)
4. ✅ Criar sugestões de melhoria (se oportunidades identificadas)

#### **Revisão Mensal de Documentação**
1. ✅ Revisar e organizar documentação de commit
2. ✅ Analisar padrões de correção para estratégias de prevenção
3. ✅ Priorizar sugestões de melhoria
4. ✅ Atualizar documentação global com novos insights

---

Este documento serve como **ÚNICA FONTE DA VERDADE** para todas as decisões arquiteturais. QUALQUER desvio destes padrões requer justificativa explícita e atualizações de documentação.