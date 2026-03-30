# Agente de IA para WhatsApp

Sistema de automação de atendimento com IA utilizando n8n, integrando WhatsApp API, LLM com memória contextual (Redis) e RAG com base vetorial (Supabase), garantindo respostas estruturadas e compatíveis com APIs externas.

## 🧠 1. Arquitetura

**Arquitetura de Automação com IA para Atendimento via WhatsApp**

1. Entrada de dados (Webhook / WhatsApp)

- Recebimento de mensagens via API oficial do WhatsApp
- Validação inicial para garantir que é uma mensagem válida (evita eventos de sistema)
  
2. Classificação de mensagem
 
Uso de um Switch Node para identificar o tipo:
- Texto
- Áudio
- Outros (fallback)
  
3. Tratamento por tipo
   
- 🔤 Texto
  - Encaminhado diretamente para o processamento
- 🎤 Áudio
  - Download do arquivo
  - Transcrição usando modelo LLM (speech-to-text)
  - Conversão para texto
- ❌ Outros formatos
  - Resposta automática:
    - “Tipo de mídia não suportado”
      
4. Normalização da entrada
   
- Centralização da mensagem em formato texto
- Padronização para consumo pelo agente

5. Camada de IA (Agente LLM)
   
Componentes:

- LLM (Gemini) → geração da resposta
- Memória (Redis) → contexto da conversa
- RAG (Supabase Vector Store) → busca de documentos
- Embeddings → indexação e recuperação semântica
  
Função:

- Interpretar intenção do usuário
- Decidir se usa RAG ou resposta direta
- Gerar resposta estruturada
  
6. Pós-processamento (Structured Output)
   
- Validação da saída via Structured Parser
- Garantia de formato JSON padronizado:

```bash
[
  {
    "mensagem_texto": "...",
    "links_externos": []
  }
]
```

7. Orquestração de envio
   
- Loop sobre múltiplas mensagens (se necessário)
- Identificação do tipo:
  - Texto simples
  - Botão (CTA URL)
    
8. Entrega
   
- Formatação final para API do WhatsApp
- Envio via HTTP Request
  
9. Pipeline de conhecimento (RAG - ingestão)
    
- Upload de PDFs
- Extração de conteúdo
- Geração de embeddings
- Armazenamento no Supabase

## 🧩 2. Representação visual

```bash
[WhatsApp API]
       ↓
[Webhook Trigger]
       ↓
[Validação de Mensagem]
       ↓
[Switch: Tipo]
   ├── Texto ───────────────┐
   ├── Áudio → Transcrição ─┤
   └── Outro → Fallback     │
                            ↓
                [Mensagem Normalizada]
                            ↓
                [Agente LLM]
          ├── Memória (Redis)
          ├── RAG (Supabase)
          └── Embeddings
                            ↓
            [Structured Output Parser]
                            ↓
               [Loop + Formatação]
                            ↓
                [WhatsApp API Send]

```
