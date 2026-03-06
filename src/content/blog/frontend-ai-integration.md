---
title: '前端与 AI：LLM 集成实战指南'
description: '学习如何在 Web 应用中集成大语言模型，实现 AI 聊天、智能问答、内容生成等功能'
pubDate: '2024-01-23T00:00:00Z'
tags: ['框架']
---

# 前端与 AI：LLM 集成实战指南

人工智能正在改变 Web 开发的方式。本文将介绍如何在前端应用中集成大语言模型（LLM）。

## LLM API 基础

### OpenAI API 集成

```javascript
// 基础 API 调用
async function chatWithAI(messages) {
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'gpt-4o',
      messages: messages,
      temperature: 0.7,
      max_tokens: 1000
    })
  });
  
  const data = await response.json();
  return data.choices[0].message.content;
}

// 使用示例
const messages = [
  { role: 'system', content: 'You are a helpful assistant.' },
  { role: 'user', content: 'Explain React hooks in simple terms.' }
];

const response = await chatWithAI(messages);
console.log(response);
```

### 消息格式

```typescript
// 消息类型
type Message = {
  role: 'system' | 'user' | 'assistant';
  content: string;
  name?: string;  // 可选，用于多轮对话
};

// 构建对话上下文
const conversation: Message[] = [
  {
    role: 'system',
    content: `你是一个专业的前端开发工程师。
    - 回答问题要简洁明了
    - 代码示例要完整可运行
    - 适当使用中文解释`
  },
  {
    role: 'user',
    content: '什么是 React 的 useEffect？'
  }
];
```

## 流式响应实现

```javascript
// 流式响应处理
async function* streamChat(messages) {
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'gpt-4o',
      messages: messages,
      stream: true  // 启用流式
    })
  });

  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  
  let buffer = ';
  
  while (true) {
    const { done, value } = await reader.read();
    
    if (done) break;
    
    buffer += decoder.decode(value);
    const lines = buffer.split('\n');
    buffer = lines.pop() || ';
    
    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = line.slice(6);
        
        if (data === '[DONE]') {
          return;
        }
        
        try {
          const parsed = JSON.parse(data);
          const content = parsed.choices[0]?.delta?.content;
          
          if (content) {
            yield content;
          }
        } catch (e) {
          // 忽略解析错误
        }
      }
    }
  }
}

// React 组件中使用
function ChatComponent() {
  const [messages, setMessages] = useState([]);
  const [isStreaming, setIsStreaming] = useState(false);
  
  const handleSend = async (input) => {
    const newMessages = [
      ...messages,
      { role: 'user', content: input }
    ];
    
    setMessages(newMessages);
    setIsStreaming(true);
    
    let assistantMessage = ';
    
    for await (const chunk of streamChat(newMessages)) {
      assistantMessage += chunk;
      setMessages([
        ...newMessages,
        { role: 'assistant', content: assistantMessage }
      ]);
    }
    
    setIsStreaming(false);
  };
  
  // 渲染聊天界面...
}
```

## 前端 AI 应用架构

### 聊天应用

```jsx
// React 聊天组件
import { useState, useRef, useEffect } from 'react';

function AIChat() {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState(');
  const [isLoading, setIsLoading] = useState(false);
  const messagesEndRef = useRef(null);
  
  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };
  
  useEffect(() => {
    scrollToBottom();
  }, [messages]);
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    
    if (!input.trim() || isLoading) return;
    
    const userMessage = { role: 'user', content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput(');
    setIsLoading(true);
    
    try {
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ 
          messages: [...messages, userMessage] 
        })
      });
      
      const data = await response.json();
      
      setMessages(prev => [...prev, {
        role: 'assistant',
        content: data.message.content
      }]);
    } catch (error) {
      console.error('Chat error:', error);
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <div className="chat-container">
      <div className="messages">
        {messages.map((msg, i) => (
          <div key={i} className={`message ${msg.role}`}>
            <Avatar role={msg.role} />
            <div className="content">{msg.content}</div>
          </div>
        ))}
        {isLoading && <TypingIndicator />}
        <div ref={messagesEndRef} />
      </div>
      
      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="输入消息..."
          disabled={isLoading}
        />
        <button type="submit" disabled={isLoading}>
          发送
        </button>
      </form>
    </div>
  );
}
```

### AI 辅助编码

```javascript
// 代码补全功能
class CodeAssistant {
  constructor() {
    this.debounceTimer = null;
  }
  
  async suggestCompletion(code, cursorPosition) {
    // 防抖处理
    return new Promise((resolve) => {
      clearTimeout(this.debounceTimer);
      
      this.debounceTimer = setTimeout(async () => {
        try {
          const response = await fetch('/api/code/complete', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              code,
              cursorPosition,
              language: 'javascript'
            })
          });
          
          const data = await response.json();
          resolve(data.suggestions);
        } catch (error) {
          resolve([]);
        }
      }, 300);
    });
  }
}

// 使用示例
const editor = document.getElementById('editor');
const assistant = new CodeAssistant();

editor.addEventListener('input', async (e) => {
  const suggestions = await assistant.suggestCompletion(
    editor.value,
    editor.selectionStart
  );
  
  showAutocomplete(editor, suggestions);
});
```

### 内容生成

```javascript
// AI 写作助手
class WritingAssistant {
  async generate(options) {
    const prompt = this.buildPrompt(options);
    
    const response = await fetch('/api/ai/generate', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        prompt,
        type: options.type,
        maxLength: options.maxLength || 500
      })
    });
    
    return response.json();
  }
  
  buildPrompt(options) {
    const prompts = {
      blog: `写一篇关于 ${options.topic} 的技术博客文章。
             要求：
             - 使用通俗易懂的语言
             - 包含实际代码示例
             - 适当使用小标题
             - 字数：${options.maxLength || 500} 字`,
             
      email: `写一封关于 ${options.topic} 的邮件。
              收件人：${options.recipient}
              语气：${options.tone || 'professional'}`,
              
      summary: `用简洁的语言总结以下内容：
                ${options.content}
                保留关键信息，忽略细节。`
    };
    
    return prompts[options.type];
  }
}

// 使用
const assistant = new WritingAssistant();

// 生成博客
const blogPost = await assistant.generate({
  type: 'blog',
  topic: 'React 18 新特性',
  maxLength: 1000
});

// 生成邮件
const email = await assistant.generate({
  type: 'email',
  topic: '项目进度汇报',
  recipient: 'manager@example.com',
  tone: 'professional'
});
```

## 向量搜索集成

```javascript
// 使用向量存储实现语义搜索
class SemanticSearch {
  constructor() {
    this.embeddings = null;
  }
  
  // 生成文本嵌入
  async embedText(text) {
    const response = await fetch('/api/embeddings', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ text })
    });
    
    const data = await response.json();
    return data.embedding;
  }
  
  // 语义搜索
  async search(query, documents, topK = 5) {
    // 查询向量化
    const queryEmbedding = await this.embedText(query);
    
    // 计算相似度
    const results = await Promise.all(
      documents.map(async (doc) => {
        const docEmbedding = await this.embedText(doc.content);
        const similarity = this.cosineSimilarity(
          queryEmbedding,
          docEmbedding
        );
        
        return { ...doc, similarity };
      })
    );
    
    // 排序返回 topK
    return results
      .sort((a, b) => b.similarity - a.similarity)
      .slice(0, topK);
  }
  
  // 余弦相似度
  cosineSimilarity(a, b) {
    const dotProduct = a.reduce((sum, val, i) => sum + val * b[i], 0);
    const magnitudeA = Math.sqrt(a.reduce((sum, val) => sum + val * val, 0));
    const magnitudeB = Math.sqrt(b.reduce((sum, val) => sum + val * val, 0));
    
    return dotProduct / (magnitudeA * magnitudeB);
  }
}
```

## RAG (检索增强生成)

```javascript
// RAG 实现
class RAGSystem {
  constructor() {
    this.search = new SemanticSearch();
    this.docs = [];
  }
  
  // 初始化知识库
  async initializeKnowledgeBase(docs) {
    this.docs = docs;
    // 文档预处理和索引...
  }
  
  // 问答
  async answer(question) {
    // 1. 检索相关文档
    const relevantDocs = await this.search.search(
      question,
      this.docs,
      5
    );
    
    // 2. 构建 prompt
    const context = relevantDocs
      .map(doc => doc.content)
      .join('\n\n');
    
    const prompt = `基于以下参考资料回答问题。
                   如果资料中没有相关信息，请如实说明。
                   
                   参考资料：
                   ${context}
                   
                   问题：${question}
                   
                   回答：`;
    
    // 3. 生成回答
    const response = await fetch('/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        messages: [
          { role: 'system', content: '你是一个知识渊博的助手。' },
          { role: 'user', content: prompt }
        ]
      })
    });
    
    const data = await response.json();
    
    return {
      answer: data.message.content,
      sources: relevantDocs.map(d => d.metadata)
    };
  }
}
```

## 安全考虑

```javascript
// API 密钥保护
// 前端不应该直接暴露 API 密钥

// 方案1：使用后端代理
// 前端 -> 后端 API -> LLM API

// 后端代理
app.post('/api/chat', authenticate, async (req, res) => {
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`
    },
    body: JSON.stringify(req.body)
  });
  
  // 转发响应
  response.body.pipe(res);
});

// 方案2：使用环境变量和代理
// .env
// VITE_API_URL=/api

// vite.config.js
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'https://api.openai.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '/v1')
      }
    }
  }
});

// 输入验证和过滤
function sanitizeInput(input) {
  // 移除潜在的恶意提示注入
  return input
    .replace(/^system:/i, ')
    .replace(/^ignore previous/i, ')
    .replace(/\b(jailbreak|override)\b/gi, ');
}
```

## 成本优化

```javascript
// 成本控制
class CostManager {
  constructor() {
    this.usage = {
      promptTokens: 0,
      completionTokens: 0,
      totalCost: 0
    };
    
    this.pricing = {
      'gpt-4o': { prompt: 0.005, completion: 0.015 },  // per 1K tokens
      'gpt-4o-mini': { prompt: 0.0015, completion: 0.004 }
    };
  }
  
  calculateCost(model, usage) {
    const prices = this.pricing[model];
    const promptCost = (usage.promptTokens / 1000) * prices.prompt;
    const completionCost = (usage.completionTokens / 1000) * prices.completion;
    
    return promptCost + completionCost;
  }
  
  // 限制 token 数量
  truncateMessages(messages, maxTokens = 4000) {
    // 从最新的消息开始，保留系统提示
    const systemMessage = messages.find(m => m.role === 'system');
    const recentMessages = messages.filter(m => m.role !== 'system');
    
    // 简单截断，实际应该用 tokenizer
    const estimatedTokens = messages.reduce(
      (sum, m) => sum + m.content.length / 4, 
      0
    );
    
    if (estimatedTokens <= maxTokens) {
      return messages;
    }
    
    // 保留系统消息和最新消息
    return [
      systemMessage,
      ...recentMessages.slice(-10)
    ].filter(Boolean);
  }
}
```

## 总结

将 AI 集成到前端应用中可以显著提升用户体验：

1. **流式响应**：提供即时反馈，改善用户体验
2. **上下文管理**：维护对话历史
3. **RAG 系统**：结合私有数据提供准确答案
4. **安全考虑**：使用后端代理保护 API 密钥
5. **成本控制**：优化 token 使用

通过合理使用 LLM，可以构建更智能、更具交互性的 Web 应用。
