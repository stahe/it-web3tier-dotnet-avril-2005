# Creazione di un'applicazione web a tre livelli con Spring.NET e VB.NET

➡️ Corso correlato:  
[Creazione di un'applicazione web a tre livelli con Spring.NET e VB.NET](https://stahe.github.io/it-web3tier-dotnet-avril-2005/)

---

## Introduzione

Questo documento spiega come sviluppare un'**applicazione web a tre livelli** utilizzando **VB.NET**, **ASP.NET** e **Spring.NET**.  

L'obiettivo è dimostrare come strutturare un'applicazione separando chiaramente:
- l'interfaccia utente
- la logica di business
- l'accesso ai dati
Il framework **Spring.NET** viene utilizzato per configurare e assemblare i componenti dell'applicazione utilizzando il principio **IoC (Inversion of Control)**.

Questo approccio rende possibile, in particolare, modificare l'implementazione di un livello senza influire sulle altre parti dell'applicazione. 

---

## Obiettivi del tutorial

Gli obiettivi principali di questo documento sono:

- scrivere un'**applicazione web a 3 livelli**:
  - interfaccia utente
  - livello business
  - livello di accesso ai dati
- configurare l'applicazione con **Spring IoC**
- produrre **versioni multiple dell'applicazione** modificando l'implementazione di uno o più livelli per illustrare la flessibilità dell'architettura. 

---

## Strumenti utilizzati

Il tutorial si avvale dei seguenti strumenti:

- **Visual Studio .NET** — ambiente di sviluppo
- **Cassini** — server web per l'esecuzione dell'applicazione
- **NUnit** — framework per i test unitari
- **Spring.NET** — configurazione e integrazione dei vari livelli dell'applicazione web

---

## Livello del documento

Questo documento è destinato a un pubblico di livello **da intermedio ad avanzato**. Per comprenderlo è necessaria una conoscenza approfondita di diversi concetti relativi a .NET e allo sviluppo web. 

---

## Prerequisiti consigliati

Per seguire efficacemente questo tutorial, si consiglia di avere familiarità con:

- il **linguaggio VB.NET**
- **lo sviluppo web con ASP.NET**
- il principio **IoC (Inversion of Control)**
- le basi del framework **Spring.NET** 

---

## Risorse consigliate

Le seguenti risorse possono essere utili per acquisire i prerequisiti:

- *Introduzione a VB.NET attraverso esempi*
- *Sviluppo web con ASP.NET 1.1*
- *Spring IoC per .NET*
- Documentazione ufficiale **Spring.NET**

---

## Contesto e approccio didattico

Questo tutorial si ispira a un documento simile creato nell'ecosistema Java:

**Architetture a 3 livelli e architetture MVC con Struts, Spring e Java**

L'obiettivo è dimostrare che:

- le architetture **Java (J2EE)** e **.NET** si basano su principi molto simili;
- le competenze acquisite in un ambiente possono essere **riutilizzate nell'altro**. 

---

## Architettura presentata

L'applicazione sviluppata segue un'architettura **MVC a tre livelli**:

Serge Tahé, aprile 2005