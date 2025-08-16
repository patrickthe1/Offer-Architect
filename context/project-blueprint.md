# offer architect: A Project Blueprint

## 1. Executive Summary

This document serves as the core blueprint for the offer architect project, a web-based application designed to help founders engineer irresistible offers. The goal is to build a robust, functional backend using Node.js, Express, and PostgreSQL. This backend will serve as the "brain" of the application, orchestrating the collection of user data, its synthesis via an AI model (Gemini), and the generation of a complete offer blueprint. The frontend will be a separate, decoupled layer, to be built after the backend is fully functional and tested. This backend-first approach ensures the core logic is solid before investing time in the user interface.

## 2. The Problem Statement

The target user is a founder like Chantal, a 29-year-old self-taught developer in Kigali. She has a high-quality product—for example, a SaaS for managing small business finances—but struggles to acquire customers. Her core issue is not her product's functionality, but her offer's lack of differentiation. She's competing with free tools and manual bookkeeping, and her value proposition is seen as a commodity.

**Surface Pain:** Chantal's sales conversations are frustrating. Potential clients are polite but non-committal, often asking for discounts or needing to "think about it." She's selling features ("our tool automates reporting") rather than outcomes ("we'll save you 10 hours a week and reduce your accounting errors by 90%").

**Internal Pain:** The constant polite rejections are eroding her confidence. She questions her decision to become an entrepreneur and fears she's not cut out for the business side of building a company.

**Existential Pain:** She faces the terrifying prospect of her runway running out, forcing her to shut down her passion project and return to a soul-crushing corporate job. She needs a way to fundamentally change her approach to selling, but she doesn't have the time or money to hire a consultant or take a long, generic marketing course.

## 3. The Solution: offer architect

offer architect is a strategic tool, not a marketing gimmick. It guides Chantal through a series of focused, intelligent questions that force her to think through her offer using the Alex Hormozi's proven Value Equation framework.

> **Value = (Dream Outcome x Perceived Likelihood of Achievement) / (Perceived Time Delay x Perceived Effort & Sacrifice)**

The tool will take her raw, feature-based thinking and translate it into a compelling, high-value offer blueprint, ready to be used in her next sales meeting.

### Key V1 Features

- **Guided Question Flow:** A structured, multi-step process for gathering user inputs.
- **AI-Powered Synthesis:** An engine that uses the inputs to construct a comprehensive prompt for a large language model.
- **Offer Blueprint Generation:** A final, structured output in a clean, readable format.
- **Database Persistence:** The ability to save a user's generated offers for later retrieval.


**Rationale for JSONB:** This allows us to store all the complex, unstructured offer data in a single column without needing to create a new table for every piece of data. It's highly flexible and perfect for a V1 where the schema might evolve rapidly.

