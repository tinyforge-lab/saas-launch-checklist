# Pre-Launch Legal Checklist for SaaS Product

## 1. Documents Required
- [ ] **[CRITICAL]** **Terms of Service (ToS) / Terms of Use**
    *   **WHY:** Legally binds users to your rules, limits liability, defines acceptable use, and establishes jurisdiction/venue for disputes. Essential for enforcement against abusive accounts.
- [ ] **[CRITICAL]** **Privacy Policy**
    *   **WHY:** Mandatory under GDPR, CCPA, and most global laws to disclose what data you collect, how it is used, and who it is shared with. Failure results in severe fines.
- [ ] **[CRITICAL]** **Cookie Policy**
    *   **WHY:** Distinct from the Privacy Policy; specifically details cookie usage for tracking technologies. Required by EU ePrivacy Directive to be accessible alongside consent banners.
- [ ] **[CRITICAL]** **Data Processing Agreement (DPA)**
    *   **WHY:** Required under GDPR Article 28 if you process personal data on behalf of EU customers (B2B SaaS). Ensures legal transfer of responsibility for data security and compliance between your company and the customer.
- [ ] **[NICE TO HAVE]** **End User License Agreement (EULA)**
    *   **WHY:** Only necessary if distributing licensed executable software or standalone modules outside a web browser context. Web-based SaaS typically relies on ToS instead.

## 2. GDPR/CCPA Compliance
- [ ] **[CRITICAL]** **Consent Management Platform (CMP) Integration**
    *   **WHY:** Required to record and manage user consent for cookies and data processing before any tracking scripts fire. Cannot rely on implied consent.
- [ ] **[CRITICAL]** **Data Subject Rights Page (/privacy-requests)**
    *   **WHY:** Legal obligation under GDPR/CCPA to provide a direct channel for users to request access, export, correction, or deletion of their personal data within statutory timeframes.
- [ ] **[NICE TO HAVE]** **Record of Processing Activities (RoPA)**
    *   **WHY:** Internal requirement under GDPR Article 30. Documents what data flows through your systems; needed for regulatory audits and risk assessment.
- [ ] **[CRITICAL]** **Data Retention Policy**
    *   **WHY:** Laws require you to delete data when no longer necessary. You must define specific retention periods (e.g., "7 years after account closure") in your legal docs.
- [ ] **[CRITICAL]** **Breach Notification Plan**
    *   **WHY:** GDPR requires notifying authorities within 72 hours of a breach; CCPA requires notifying users for California data breaches. You must have an incident response workflow ready to execute.

## 3. Cookie Compliance
- [ ] **[CRITICAL]** **Consent Banner Implementation**
    *   **WHY:** Must block all non-essential cookies (analytics, marketing) until the user actively clicks "Accept". Pre-checked boxes are illegal in EU/UK and increasingly scrutinized in California.
- [ ] **[CRITICAL]** **Cookie Categorization (Necessary / Analytics / Marketing)**
    *   **WHY:** Users must consent to categories individually where possible. Necessary cookies (e.g., login session) can load without consent; others require specific permission.
- [ ] **[CRITICAL]** **Opt-Out Mechanism**
    *   **WHY:** Users must be able to withdraw consent as easily as they gave it. A "Cookie Settings" link must be visible at all times on the site footer or header.

## 4. Payment Compliance
- [ ] **[NICE TO HAVE]** **PCI DSS Compliance Documentation**
    *   **WHY:** If using Stripe/PayPal, your infrastructure is usually SAQ-A (out of scope). You still need to document that you rely on their PCI compliance and ensure you never handle raw card numbers.
- [ ] **[CRITICAL]** **Refund/Cancellation Policy**
    *   **WHY:** Consumer protection laws require clear terms regarding cancellations, refunds, and subscription auto-renewals. Ambiguous policies lead to chargebacks and regulatory action.
- [ ] **[CRITICAL]** **VAT/GST Handling Setup**
    *   **WHY:** Digital services are taxed based on the buyer's location (not your business location). You must configure automatic tax calculation to avoid liability for uncollected taxes in EU/UK/Australia/etc.

## 5. Business Foundation
- [ ] **[CRITICAL]** **Register Business Entity**
    *   **WHY:** Form an LLC or Corporation to separate personal assets from business liabilities (corporate veil). Do not operate as a sole proprietorship for SaaS products collecting payments.
- [ ] **[CRITICAL]** **Dedicated Business Bank Account**
    *   **WHY:** Essential to maintain corporate veil integrity. Mixing personal and business funds can lead to "piercing the corporate veil" lawsuits where you become personally liable.
- [ ] **[NICE TO HAVE]** **Trademark Search for Name/Logo**
    *   **WHY:** Conduct a clearance search before launch to ensure your name/logo doesn't infringe on existing marks. Prevents costly rebranding and litigation later, though not strictly required to operate.