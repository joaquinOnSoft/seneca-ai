# -*- coding: utf-8 -*-
"""
Created on Sun Jul  5 07:04:47 2026

@author: NachoWorks
"""

# Asistente Digital con Orquestación Inteligente

## 📌 Descripción
Sistema de orquestación inteligente que:
1. **Responde de forma general** usando un modelo ligero (`hadad/LFM2.5-1.2B:Q4_K_M`) para identificar la temática y derivar las consultas.
2. **Escalar a modelos expertos** en base al contexto. Actualmente el modelo clasifica la consulta y la envía al modelo experto en esa temática.
3. Los modelos utilizados son:
  **Finanzas:** "mistral"
  **Programacion:** "hf.co/MouezYazidi/CodeLlama-3.2-3B-GGUF:Q4_K_M"
  **Humanidades:** "llama3.2:3b"
  **Salud:** "gemma:2b"
  **General:** "phi4"

## 🚀 Instalación

### 1. Instalar Conda o similar para generar entorno python
