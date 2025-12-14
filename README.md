# 🌟 Flusso Avanzato: Scoring Automatico dei Dati con Gemini AI

Un workflow di **Data Science e AI** di alto livello, costruito con **n8n**, che estende un flusso di sourcing dati aggiungendo una funzione di **valutazione automatica (Scoring)** basata su Gemini AI. Questo sistema non solo trova i profili, ma ne misura anche la pertinenza rispetto a una specifica keyword di ricerca.

## ✨ Caratteristiche & Funzionalità

* **Scoring AI Avanzato:** 🧠 Utilizza un secondo **AI Agent** per analizzare ogni singolo profilo estratto e assegnare un punteggio (`Score`) da 0 a 5 in base alla sua rilevanza rispetto alla keyword di ricerca (`SEO Specialist`).
* **Doppia Fase di AI:** L'Intelligenza Artificiale è impiegata in due passaggi distinti per massima efficacia:
    1.  **Estrazione/Normalizzazione:** Pulizia dei risultati grezzi di Google.
    2.  **Scoring/Arricchimento:** Aggiunta di un campo di valutazione (`Score`) a ogni record.
* **Flusso Adattabile:** La logica e la keyword sono impostate all'inizio del flusso, permettendo di riutilizzare facilmente il workflow per diversi tipi di ricerca e scoring.

## 🚀 Struttura del Flusso (Logica Chiave)

Questo flusso dimostra un'architettura dati complessa:

1.  **Fase 1: Acquisizione Dati (Simile a Flusso 4):**
    * **Schedule Trigger** ➡️ **HTTP Request (Google Search)** ➡️ **Pulizia (Code)** ➡️ **AI Agent (Estrazione Dati)**.
2.  **Fase 2: Pre-Scoring:**
    * **Limita i risultati:** Mantiene solo un numero gestibile di record (es. 5).
3.  **Fase 3: Scoring Dettagliato (Il Cuore del Flusso):**
    * **AI Agent (AI Agent1):** Il nodo chiave che esegue l'analisi di **ogni elemento** e restituisce il punteggio da 0 a 5.
4.  **Fase 4: Archiviazione:**
    * **Code Parser2 & Create record (Airtable):** Pulisce e registra il record arricchito (inclusi Nome, Posizione, URL e il nuovo **Score**) nel database finale.

## 📺 Video di Spiegazione

Per una spiegazione dettagliata del funzionamento, della logica e della configurazione dei nodi, con un focus sull'implementazione della logica di Scoring AI, guarda il video qui sotto:

[Spiegazione dettagliata del flusso AI Scoring su YouTube](https://youtu.be/zv2m_LeGJZc)

## 🛠️ Requisiti

Per poter utilizzare questo flusso, dovrai configurare le credenziali per i seguenti servizi:

* **Google Custom Search API**
* **Google Gemini (PaLM) API Account** (Necessarie due volte: una per l'estrazione e una per lo scoring).
* **Airtable Personal Access Token Account**

---

