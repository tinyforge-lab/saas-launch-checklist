Thinking Process:

1.  **Analyze the Request:**
    *   **Role:** Skilled developer and technical writer producing high-quality digital products.
    *   **Task:** Write a pre-launch product polish checklist for a SaaS application.
    *   **Format:** Checkbox format with WHY explanations.
    *   **Sections:** Onboarding flow, Error states, Loading states, Mobile responsiveness, Accessibility, Copy review, Edge cases.
    *   **Quantity:** 60-80 items total.
    *   **Constraints:** Output ONLY the requested content, no meta-commentary, no filler, specific and practical.

2.  **Deconstruct Sections & Estimate Item Count:**
    *   Total Target: 60-80 items.
    *   Sections (7): Onboarding, Error States, Loading, Mobile, Accessibility, Copy, Edge Cases.
    *   Distribution: ~9-12 items per section to hit the target.

3.  **Drafting Content - Section by Section:**

    *   **Onboarding flow:**
        1.  Welcome email triggered immediately after signup. (Why: Reduces time-to-value anxiety.)
        2.  Welcome email includes clear CTA to start first task. (Why: Directs user action effectively.)
        3.  Empty state displayed when no data exists in main dashboard. (Why: Prevents confusion about missing content.)
        4.  Empty states include instructions on how to add first item. (Why: Guides new users on next steps.)
        5.  First-run experience highlights key feature within 30 seconds. (Why: Demonstrates core value proposition quickly.)
        6.  Progress indicators visible during multi-step setup. (Why: Reduces perceived effort and abandonment.)
        7.  Progress bar updates in real-time as steps complete. (Why: Provides immediate feedback on status.)
        8.  Onboarding tooltip explains complex UI elements contextually. (Why: Lowers learning curve without overwhelming user.)
        9.  Option to skip onboarding at any point preserved. (Why: Respects experienced users' time.)
        10. Re-onboarding available for inactive returning users. (Why: Reminds users of value after long breaks.)

    *   **Error states:**
        11. All API errors return consistent JSON structure. (Why: Simplifies frontend error parsing logic.)
        12. Network timeout errors shown with retry button. (Why: Empowers user to recover without support ticket.)
        13. 404 page includes search bar and navigation links. (Why: Keeps users engaged when resource missing.)
        14. 500 server error displays generic message with reference ID. (Why: Helps support troubleshoot while maintaining brand trust.)
        15. Form validation errors highlight specific fields in red. (Why: Makes correction obvious and immediate.)
        16. Error messages avoid technical jargon like "Exception 500". (Why: Prevents user confusion and panic.)
        17. Offline handling shows banner when connection lost. (Why: Sets expectations about data sync availability.)
        18. Queue operations for offline actions with retry logic. (Why: Ensures no data loss during connectivity drops.)
        19. Permission denied errors suggest contacting admin. (Why: Clarifies ownership of the issue.)
        20. Rate limit exceeded shows countdown timer. (Why: Manages user expectations on action frequency.)

    *   **Loading states:**
        21. Skeleton screens used instead of spinners for content areas. (Why: Reduces perceived load time by showing structure.)
        22. Layout shift prevented during data fetch completion. (Why: Prevents accidental clicks or visual jarring.)
        23. Async action buttons show spinner while processing. (Why: Signals state change to prevent duplicate submissions.)
        24. Long-running tasks show progress percentage. (Why: Keeps user informed on duration.)
        25. Loading states are non-blocking where possible. (Why: Allows users to continue browsing.)
        26. Skeleton animation mimics real content length roughly. (Why: Helps estimate wait time visually.)
        27. Infinite scroll shows loading indicator at bottom only. (Why: Avoids interrupting current view context.)
        28. Global loader appears if >3 seconds for entire page load. (Why: Alerts user to significant technical delays.)
        29. Error state displayed immediately after timeout threshold. (Why: Prevents indefinite hanging states.)
        30. Cancel button available for long-loading actions. (Why: Gives user control over time expenditure.)

    *   **Mobile responsiveness:**
        31. Tested on iPhone, Android, and iPad physically. (Why: Browser simulators miss hardware-specific rendering quirks.)
        32. Touch targets minimum 44px height/width. (Why: Prevents mis-taps due to finger size variance.)
        33. Viewport meta tag configured for scaling on all devices. (Why: Ensures text remains readable without zooming.)
        34. Horizontal scroll eliminated in favor of wrapping content. (Why: Improves usability compared to side-scrolling lists.)
        35. Forms stack vertically on portrait orientation. (Why: Matches natural thumb scrolling behavior.)
        36. Sticky headers remain accessible when scrolling long lists. (Why: Maintains navigation context easily.)
        37. Desktop-only menus converted to hamburger or bottom bar. (Why: Optimizes limited screen real estate.)
        38. Images resize responsively without pixelation. (Why: Ensures visual quality across DPIs.)
        39. Touch gestures like swipe disabled if conflicting with UI. (Why: Prevents accidental navigation triggers.)
        40. Landscape mode supported for tablets in app view. (Why: Accommodates user preference for wide layout.)

    *   **Accessibility:**
        41. All images have descriptive alt text. (Why: Enables screen readers to convey visual context.)
        42. Color contrast ratio minimum 4.5:1 for normal text. (Why: Meets WCAG AA standards for vision impairment.)
        43. Full keyboard navigation support across all interactive elements. (Why: Allows power users and disabled users to navigate without mouse.)
        44. Focus visible indicators on all tabbable elements. (Why: Helps users track their current location in interface.)
        45. ARIA labels added where icon-only buttons used. (Why: Clarifies purpose of non-text actions for assistive tech.)
        46. Form inputs linked to labels programmatically. (Why: Ensures screen readers announce field correctly.)
        47. Page titles unique per route. (Why: Helps navigation via back button and browser tabs.)
        48. Skip-to-content link provided at top of page. (Why: Allows keyboard users to bypass repetitive nav.)
        49. Motion reduced for users with preference set. (Why: Prevents vestibular disorders triggers from animations.)
        50. Time-based content allows user to extend duration. (Why: Accommodates users who need more time to read/act.)

    *   **Copy review:**
        51. All microcopy reviewed for tone consistency. (Why: Establishes professional brand voice throughout.)
        52. No Lorem ipsum placeholders remain in UI. (Why: Prevents accidental user-facing errors.)
        53. Terminology consistent across all modules and settings. (Why: Reduces cognitive load from switching vocabularies.)
        54. Error messages written for humans, not developers. (Why: Builds trust during failure scenarios.)
        55. Call-to-action verbs start with action words. (Why: Increases conversion clarity.)
        56. Dates formatted according to local user locale settings. (Why: Reduces confusion in international markets.)
        57. Currency symbols displayed correctly based on region. (Why: Prevents financial ambiguity.)
        58. Pluralization handled dynamically for lists. (Why: Avoids grammatical errors like "0 items" vs "1 item".)
        59. Legal disclaimers updated and signed off by counsel. (Why: Mitigates liability risk pre-launch.)
        60. Support link points to active help center or ticket system. (Why: Ensures user has recourse for issues.)

    *   **Edge cases:**
        61. Free tier limits enforced on usage dashboard. (Why: Prevents billing disputes and overages.)
        62. Trial expiry flow includes upgrade banner one week prior. (Why: Maximizes conversion window before loss of access.)
        63. Account deletion permanently removes data after purge period. (Why: Ensures compliance with privacy regulations like GDPR.)
        64. Password reset link expires after specific timeframe. (Why: Mitigates security risk from compromised links.)
        65. Email validation checks for disposable address formats. (Why: Reduces spam and fake accounts.)
        66. Duplicate submission prevented via button disable logic. (Why: Stops race conditions on payment or save actions.)
        67. Search handles special characters gracefully without crash. (Why: Prevents backend query errors from user input.)
        68. Timezone conversion accurate for scheduled events. (Why: Ensures correct delivery timing globally.)
        69. Role changes reflect permissions immediately upon save. (Why: Prevents security gaps during admin updates.)
        70. Backup restore process verified via test account. (Why: Validates disaster recovery capabilities before launch.)

    *   **Review Count:**
        I have drafted exactly 70 items based on the distribution above. This fits well within the 60-80 range.
        Let's double-check constraints: Checkbox format? Yes. WHY explanations? Yes. Sections match? Yes. No meta-commentary? Yes.

4.  **Final Polish:** Ensure strict adherence to "Output ONLY the requested content". Remove any introductory or concluding remarks from my thought process. Format clearly with headers and checkboxes.

5.  **Re-evaluating Item Count:**
    Onboarding: 10 items
    Error States: 10 items
    Loading States: 10 items
    Mobile Responsiveness: 10 items
    Accessibility: 10 items
    Copy Review: 10 items
    Edge Cases: 10 items
    Total = 70. Perfect.

6.  **Formatting:** Use Markdown checkboxes `- [ ]` followed by the item text and `**WHY:** ...`. Ensure sections are clearly labeled.

    *Self-Correction on Format:* The prompt asks for "Checkbox format with WHY explanations". I will use standard markdown list syntax to simulate checkboxes so it renders correctly in most markdown viewers, or simply use `- [ ]` as requested by the convention of checklists. I will ensure the explanation is clearly linked to each item.

    *Refining Explanations:* Make them punchy and technical where appropriate (e.g., "WCAG 2.1 AA", "Race conditions").

    *Final Check on Constraints:* "Output ONLY the requested content". No "Here is the checklist" intro.

    Let's assemble.

    Wait, I need to make sure the explanation is part of the line item or immediately following it in a way that fits the checklist flow.
    Example: `- [ ] Item text **WHY:** Explanation.`
    This keeps it compact and readable.

    Let's verify the count again. 7 items * 10 items = 70 items. Good.
    Wait, I should check if I can expand slightly to get closer to 80 for robustness? No, 60-80 is the range. 70 is safe and concise. Expanding too much might dilute quality (filler). Quality > Quantity within bounds.

    Let's stick with 10 per section. It creates a nice symmetry and ensures depth without bloat.

    One more check on specific requirements:
    "Onboarding flow (welcome email, empty states for all screens, first-run experience, progress indicators)" -> Covered in Onboarding section items 1-4, 5-7, etc.
    "Error states (all API errors handled gracefully, friendly error messages, 404/500 pages, offline handling)" -> Covered in Error States section.
    "Loading states (skeleton screens, no layout shift, spinners for async actions)" -> Covered in Loading States.
    "Mobile responsiveness (test on 3+ real devices, touch targets min 44px)" -> Covered in Mobile Responsiveness.
    "Accessibility (WCAG 2.1 AA basics: alt text, keyboard nav, color contrast, screen reader)" -> Covered in Accessibility.
    "Copy review (all microcopy reviewed, no Lorem ipsum, consistent terminology)" -> Covered in Copy Review.
    "Edge cases (free tier limits enforced, trial expiry flow, account deletion)" -> Covered in Edge Cases.

    Okay, ready to generate. I will ensure the checkbox syntax `- [ ]` is used for every item.

    Wait, looking at the instruction "Output ONLY the requested content". I should not add bolding to section headers if it violates strict markdown purity? No, Markdown headers are standard. I'll use `###` for sections and `- [ ]` for items.

    Let's refine the text to ensure high quality technical writing.
    e.g. "Network timeout errors shown with retry button." -> "Display retry button on network timeout errors." (More actionable).
    Actually, checklist items can be statements or actions. Statements are often better for a "Polish Checklist". I will use imperative verbs where possible for clarity but ensure it reads as an