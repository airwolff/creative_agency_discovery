### **1. Marketing & Awareness Agent**

This agent maps to the

**"Discovery/Briefing"** and strategic client acquisition phase of the proposed operational plan<sup>111</sup>.


#### **Research Brief for: Marketing & Awareness Agent**



* **Project Goal:** To create an agent that generates interview questions for deconstructing Wolff Creative's current marketing channels, with a specific focus on understanding how its ideal clients ("people with purpose" <sup>2</sup>) discover the studio and the role of the "Maine Stories" project<sup>3</sup>. \

* **Required Knowledge & Source Files:**
    * **Persistent Knowledge (Max 10):**
        * [wolff_creative_client_portfolio.yaml]
        * [qualitative_interview_techniques.yaml]
        * [inbound_marketing_for_boutique_agencies.yaml]
        * [key_marketing_performance_indicators.yaml]
    * **Session-Specific Inputs:**
        * [user_defined_focus_areas.txt]: A list of channels to investigate (e.g., "Maine Stories project effectiveness," "Referrals from past clients," "Instagram engagement").


#### **Prompt Brief for: Marketing & Awareness Agent**



* **Agent Charter (5W1H):**
    * **Who:** Andy Wolff, Director of Operations (DoO) <sup>4</sup>, interviewing Tiffany Wolff, CEO & Chief Creative Officer (CCO)<sup>5</sup>. \

    * **What:** The agent will generate interview questions to map how ideal clients currently find Wolff Creative and to diagnose the effectiveness of existing informal marketing efforts.
    * **When:** During the initial discovery phase of building a predictable growth engine<sup>6</sup>. \

    * **Where:** In a collaborative planning session.
    * **Why:** To gather the necessary data to build a formal marketing strategy and a "living archive" that actively attracts and qualifies new leads<sup>7</sup>. \

    * **How:** The agent will take user-defined topics (e.g., "community documentarian" role <sup>8</sup>) and generate specific, probing questions. \

* **Job To Be Done (JTBD):**
    * **When** Tiffany and Andy want to create a predictable sales pipeline <sup>9</sup>, \
 \
**they want to** systematically diagnose how their brand's "connective, feminine perspective" <sup>10</sup>currently attracts clients, \
 \
**so they can** build an intentional marketing system that finds more "people with purpose"<sup>11</sup>. \

* **Core Functional Components:**
    * **Ideal Client Discovery Analysis:** Generates questions to understand the journey of clients like Buttermilk Kitchen or the Farnsworth Art Museum<sup>12</sup>. \

    * **"Maine Stories" ROI Analysis:** Generates questions to probe the strategic function and lead-generation impact of the "Maine Stories" project<sup>13</sup>. \

    * **Metrics Gap Diagnosis:** Generates questions to establish a baseline for financial and performance reporting, a key responsibility of the DoO<sup>14</sup>. \

* **Acceptance Criteria & Test Cases:**
    * **Test Case 1: Ideal Client Discovery**
        * **Given:** The user provides the focus area "Farnsworth Art Museum." <sup>15</sup> \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions probing the origin of the lead (e.g., "How did the initial conversation with the Farnsworth start? Was it a referral, or did they find our work online?").
    * **Test Case 2: "Maine Stories" ROI**
        * **Given:** The user provides the focus area "Maine Stories." <sup>16</sup> \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions about its business impact (e.g., "Can we trace any new client inquiries directly back to a feature in the Maine Stories series?", "How does the project reinforce our role as a 'community documentarian'?" <sup>17</sup>). \



---


### **2. Sales & Conversion Agent**

This agent maps to the

**"Proposal/Pitch"** phase of the client workflow<sup>18</sup>.


#### **Research Brief for: Sales & Conversion Agent**



* **Project Goal:** To create an agent that generates interview questions to map and formalize the sales process for both one-time projects and potential retainers, reflecting the need to secure clients like Afterglow Floral (project) and larger organizations like NOAA (potential retainer)<sup>19</sup>. \

* **Required Knowledge & Source Files:**
    * **Persistent Knowledge (Max 10):**
        * [wolff_creative_service_portfolio.yaml]
        * [consultative_selling_techniques.yaml]
        * [retainer_vs_project_pricing_models.yaml]
        * [proposal_writing_for_creatives.yaml]
    * **Session-Specific Inputs:**
        * [user_defined_sales_stages.txt]: The current known sales steps (e.g., "Initial inquiry," "Chemistry call," "Proposal sent").


#### **Prompt Brief for: Sales & Conversion Agent**



* **Agent Charter (5W1H):**
    * **Who:** Andy Wolff (DoO) <sup>20</sup>and Tiffany Wolff (CCO)<sup>21</sup>. \

    * **What:** The agent will generate questions to document the current sales workflow in order to standardize it.
    * **When:** During the design of the "Automated & Personal Client Journey" system<sup>22</sup>. \

    * **Where:** In a collaborative planning session.
    * **Why:** To eliminate guesswork and create a consistent, premium boutique experience from the first point of contact<sup>23</sup>. \

    * **How:** By taking a sale type ("Project" or "Retainer") as input and generating questions that trace the process from lead to close, focusing on how the brand's core value—empathy and strategic clarity—is communicated<sup>24</sup>. \

* **Job To Be Done (JTBD):**
    * **When** Andy and Tiffany need to standardize their sales process, **they want to** clearly map the steps and decisions involved in selling projects versus retainers, **so they can** automate administrative touchpoints and allow Tiffany to focus on the human connection<sup>25</sup>. \

* **Core Functional Components:**
    * **Project Sales Workflow:** Generates questions to map the process for fixed-scope projects, like the branding for Maker's Aly<sup>26</sup>. \

    * **Value-Based Retainer Workflow:** Generates questions to map the distinct process for securing larger, higher-value clients, informed by the NOAA engagement<sup>272727</sup>. \

* **Acceptance Criteria & Test Cases:**
    * **Test Case 1: Project Sales**
        * **Given:** The user specifies the "one-time project" workflow for a client like "Thirstë"<sup>28</sup>. \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output includes questions about scoping and pitching (e.g., "Walk me through how we went from an inquiry from Thirstë to a signed contract for branding and illustration.").
    * **Test Case 2: Value-Based Sales**
        * **Given:** The user specifies the "high-value client" workflow, using NOAA as a model<sup>29</sup>. \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions about communicating the unique "human lens" value proposition (e.g., "How did we convince a government agency that our 'connective, feminine perspective' was the right solution for them?" <sup>303030</sup>). \



---


### **3. Client Onboarding Agent**

This agent maps to the

**"Project Kick-off"** phase of the client workflow<sup>31</sup>.


#### **Research Brief for: Client Onboarding Agent**



* **Project Goal:** To create an agent that generates interview questions to document the client onboarding process, ensuring it consistently establishes a relationship of trust and clarity, making clients feel they are "working with a good friend who gets it"<sup>32</sup>. \

* **Required Knowledge & Source Files:**
    * **Persistent Knowledge (Max 10):**
        * [client_onboarding_best_practices.yaml]
        * [project_kickoff_meeting_agendas.yaml]
        * [setting_client_expectations.yaml]
        * [wolff_creative_client_testimonials.yaml]
    * **Session-Specific Inputs:**
        * [current_onboarding_documents.txt]: A list of any existing client intake forms or welcome packets.


#### **Prompt Brief for: Client Onboarding Agent**



* **Agent Charter (5W1H):**
    * **Who:** Andy Wolff (DoO) <sup>33</sup>, documenting the process currently executed by Tiffany Wolff (CCO)<sup>34</sup>. \

    * **What:** The agent will generate questions to map every step of the client onboarding process.
    * **When:** During the initial phase of architecting the end-to-end client journey<sup>3535</sup>. \

    * **Where:** In a workflow mapping session.
    * **Why:** To formalize the critical first steps of the client relationship, ensuring the "premium, boutique experience" is delivered consistently<sup>36</sup>. \

    * **How:** By generating checklists of questions covering kick-off meetings, information gathering, and tool setup, ensuring the process delivers the "confidence boost" mentioned in testimonials<sup>37</sup>. \

* **Job To Be Done (JTBD):**
    * **When** a new client signs on, **Andy needs to** implement a standardized onboarding process, **so that** the experience is seamless and Tiffany can immediately focus on the creative work that provides "clarity to lots of big ideas"<sup>383838</sup>. \

* **Core Functional Components:**
    * **Kick-off and Discovery:** Generates questions to understand how Tiffany currently helps clients find "the true story" of their business at the start of an engagement<sup>39</sup>. \

    * **Logistics & Tooling:** Generates questions to identify all the administrative setup steps (e.g., software access, file sharing) that can be systematized.
* **Acceptance Criteria & Test Cases:**
    * **Test Case 1: Kick-off Process**
        * **Given:** The user selects "Project Kick-off."
        * **When:** The agent is prompted to generate questions.
        * **Then:** The output includes questions about the first meeting post-contract (e.g., "What is the primary goal of the kick-off call?", "What information do we need from the client before we can begin creative work?").
    * **Test Case 2: Onboarding for Clarity**
        * **Given:** The user asks about delivering "clarity"<sup>40</sup>. \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions like, "What specific activities or conversations during onboarding help a founder distill their vision?".


---


### **4. Service Delivery Agent**

This agent maps to the

**"Design/Development/Production"** and **"Revisions/Feedback Rounds"** phases<sup>41</sup>.


#### **Research Brief for: Service Delivery Agent**



* **Project Goal:** To create an agent that generates questions to document Tiffany Wolff's unique creative and production workflow, including her aesthetic choices ("naturalism, warmth") <sup>42</sup>and the desired outcomes of the "Creative Hub Toolkit" (standardized post-production and data management)<sup>43</sup>. \

* **Required Knowledge & Source Files:**
    * **Persistent Knowledge (Max 10):**
        * [wolff_creative_aesthetic_deconstruction.yaml]
        * [agile_vs_waterfall_project_management.yaml]
        * [client_feedback_management.yaml]
        * [digital_asset_management_for_photographers.yaml]
    * **Session-Specific Inputs:**
        * [list_of_creative_tools.txt]: A list of software currently used for photography and design.


#### **Prompt Brief for: Service Delivery Agent**



* **Agent Charter (5W1H):**
    * **Who:** Andy Wolff (DoO) <sup>44</sup>, documenting Tiffany Wolff's (CCO) <sup>45</sup> creative process. \

    * **What:** The agent will generate questions to detail the service delivery phase, from initial concept to final revisions.
    * **When:** When designing the operational systems that support, but do not interfere with, the creative work<sup>46</sup>. \

    * **Where:** In a creative workflow mapping session.
    * **Why:** To document the "secret sauce" of the creative process, which is essential for scaling the business without diluting the founder-led brand essence<sup>4747</sup>. \

    * **How:** By generating specific questions about creative execution, client collaboration, feedback rounds, and the technical specifics of post-production and data archival<sup>48</sup>. \

* **Job To Be Done (JTBD):**
    * **To** overcome the "founder's paradox" and create a scalable system<sup>49494949</sup>, \
 \
**Andy needs to** document Tiffany's unique creative workflow, **so they can** standardize processes and potentially delegate specific tasks in the future without losing the brand's signature aesthetic.
* **Core Functional Components:**
    * **Creative Execution Workflow:** Generates questions about how the "connective, feminine perspective" <sup>50</sup> is translated into tangible design and photography choices. \

    * **Client Collaboration & Revisions:** Generates questions about managing the feedback process to maintain momentum and client confidence.
    * **Technical Workflow (Digi-Tech):** Generates questions to map the entire process from RAW file to final delivery and archival, in line with the "Creative Hub Toolkit" goals<sup>515151</sup>. \

* **Acceptance Criteria & Test Cases:**
    * **Test Case 1: Creative Process**
        * **Given:** The user asks about the branding process for a client like "Afterglow Floral"<sup>52</sup>. \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions about translating abstract ideas into visuals (e.g., "How did you translate the idea of 'funhouse mirror inspired flowers' into the final brand assets?").
    * **Test Case 2: Technical Workflow**
        * **Given:** The user selects "Data Management." <sup>53</sup> \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions aimed at creating a "bulletproof" archival strategy (e.g., "Describe the current process for backing up RAW files from a shoot. Where are the vulnerabilities?").


---


### **5. Billing & Invoicing Agent**

This agent maps to the need to enhance

**"Administrative Workflows"** <sup>54</sup>and financial reporting<sup>55</sup>.


#### **Research Brief for: Billing & Invoicing Agent**



* **Project Goal:** To create an agent that generates questions to map the complete billing and invoicing process, specifically to address the challenge of "irregular cash flows" from project-based work with other small businesses<sup>56</sup>. \

* **Required Knowledge & Source Files:**
    * **Persistent Knowledge (Max 10):**
        * [agency_billing_models.yaml]
        * [accounts_receivable_best_practices.yaml]
        * [tools_for_financial_reporting.yaml]
        * [managing_seasonal_cash_flow.yaml]
    * **Session-Specific Inputs:**
        * [sample_invoices.pdf]: Example invoices for different project types.


#### **Prompt Brief for: Billing & Invoicing Agent**



* **Agent Charter (5W1H):**
    * **Who:** Andy Wolff (DoO) <sup>57</sup>, who is responsible for organizing financial data<sup>58</sup>. \

    * **What:** The agent will generate questions to map the current billing, invoicing, and collections process.
    * **When:** During the implementation of the "Centralized Operational Hub"<sup>59</sup>. \

    * **Where:** During a financial process audit.
    * **Why:** To gain the strategic clarity needed to build a more profitable business and mitigate the risks of seasonal fluctuations and volatile cash flow<sup>6060606060</sup>. \

    * **How:** By generating targeted questions about invoice creation, payment schedules for projects (e.g., 50% deposit), and how overdue invoices are handled.
* **Job To Be Done (JTBD):**
    * **To** address the challenge of irregular cash flow <sup>61</sup>and achieve sustainable profitability<sup>62</sup>, \
 \
**Andy needs to** map the entire billing and collections process, **so he can** implement a reliable system and generate clear financial reports for Tiffany.
* **Core Functional Components:**
    * **Project-Based Billing:** Generates questions about deposits, milestone payments, and final invoicing.
    * **Collections Process:** Creates questions to understand how overdue invoices are currently handled.
    * **Financial Reporting:** Generates questions to determine what data is needed to create simple, clear reports on business health<sup>63</sup>. \

* **Acceptance Criteria & Test Cases:**
    * **Test Case 1: Billing Triggers**
        * **Given:** The user selects "Project Billing."
        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions about payment scheduling (e.g., "What event triggers an invoice? Is it a specific date or the completion of a milestone like 'Final Delivery'?" <sup>64</sup>). \

    * **Test Case 2: Collections**
        * **Given:** The user asks about "Overdue Invoices."
        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions about the current process (e.g., "At what point is an invoice considered late, and what is the first step we take?").


---


### **6. Support & Relationship Management Agent**

This agent maps to the

**"Post-Project Follow-up"** phase <sup>65</sup>and the core brand value of building "lasting relationships"<sup>66</sup>.


#### **Research Brief for: Support & Relationship Management Agent**



* **Project Goal:** To create an agent that generates questions to formalize the post-project relationship management process, turning the informal "good friend" feeling into a structured system for client retention and future opportunity identification<sup>67</sup>. \

* **Required Knowledge & Source Files:**
    * **Persistent Knowledge (Max 10):**
        * [customer_relationship_management_frameworks.yaml]
        * [client_feedback_collection_methods.yaml]
        * [proactive_client_communication_strategies.yaml]
        * [wolff_creative_brand_ethos.yaml]
    * **Session-Specific Inputs:**
        * [list_of_top_clients.txt]: A list of key clients like Maker's Aly to use as examples<sup>68</sup>. \



#### **Prompt Brief for: Support & Relationship Management Agent**



* **Agent Charter (5W1H):**
    * **Who:** Andy Wolff (DoO) <sup>69</sup>and Tiffany Wolff (CCO)<sup>70</sup>. \

    * **What:** The agent will generate questions to define a formal process for post-project follow-up, support, and relationship nurturing.
    * **When:** When designing the final stage of the end-to-end client journey<sup>717171</sup>. \

    * **Where:** In a strategic planning session.
    * **Why:** To ensure consistent client care, identify opportunities for future work, and solidify the agency's role as a long-term partner, not just a one-time vendor.
    * **How:** By generating questions that probe for specific actions related to follow-up schedules, feedback mechanisms, and checking in on the client's business health.
* **Job To Be Done (JTBD):**
    * **To** transform informal client goodwill into a strategic asset, **Andy and Tiffany need to** design a formal follow-up process, **so they can** ensure long-term satisfaction, foster loyalty, and generate repeat business and referrals.
* **Core Functional Components:**
    * **Post-Project Follow-up:** Generates questions to define a follow-up schedule (e.g., 30-day, 90-day check-ins).
    * **Ongoing Value & Support:** Creates questions to explore how to provide value even after a project is complete.
* **Acceptance Criteria & Test Cases:**
    * **Test Case 1: Follow-up Process**
        * **Given:** The user selects "Follow-up Process."
        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions about timing and purpose (e.g., "How long after final delivery do we check in?", "What is the goal of that check-in beyond just saying hello?").
    * **Test Case 2: Relationship Building**
        * **Given:** The user asks about maintaining the "'good friend who gets it'" relationship<sup>72</sup>. \

        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions like, "What small, non-billable action could we take 3 months post-project to reinforce our partnership?".


---


### **7. Offboarding & Advocacy Agent**

This agent maps to the

**"Final Delivery/Launch"** <sup>73</sup>and

**"Post-Project Follow-up"** <sup>74</sup> phases, with a focus on asset creation.


#### **Research Brief for: Offboarding & Advocacy Agent**



* **Project Goal:** To create an agent that generates questions to establish a formal process for project wrap-up, standardizing the collection of powerful testimonials and developing a structured approach to encourage client referrals. This directly supports the creation of the "Living Archive"<sup>75</sup>. \

* **Required Knowledge & Source Files:**
    * **Persistent Knowledge (Max 10):**
        * [client_offboarding_checklists.yaml]
        * [how_to_ask_for_testimonials_and_reviews.yaml]
        * [customer_advocacy_programs.yaml]
        * [wolff_creative_client_testimonials.yaml]
    * **Session-Specific Inputs:**
        * [final_delivery_email_templates.txt]: Any existing templates used for project completion.


#### **Prompt Brief for: Offboarding & Advocacy Agent**



* **Agent Charter (5W1H):**
    * **Who:** Andy Wolff (DoO) <sup>76</sup>and Tiffany Wolff (CCO)<sup>77</sup>. \

    * **What:** The agent will generate questions to formalize the final phase of the client lifecycle, focusing on testimonial and referral generation.
    * **When:** When designing the systems to attract ideal clients and build a predictable growth engine<sup>78</sup>. \

    * **Where:** In a marketing and operations planning session.
    * **Why:** To systematically convert every satisfied client into an active advocate who can provide the social proof needed to attract the next ideal client.
    * **How:** By providing targeted questions that deconstruct the end-of-project process and identify the perfect moment and method for requesting testimonials and referrals.
* **Job To Be Done (JTBD):**
    * **To** systematically capture marketing assets from completed work, **Andy needs to** design a standard offboarding process, **so that** every successful project yields a powerful testimonial that reinforces the brand's value proposition (e.g., providing "confidence" and "clarity" <sup>79</sup>). \

* **Core Functional Components:**
    * **Project Wrap-up & Delivery:** Generates questions to formalize the final handover of deliverables, ensuring a positive final impression.
    * **Testimonial Collection:** Creates questions to standardize the process of asking for and guiding clients to provide specific, powerful testimonials like those already collected <sup>80</sup>. \

    * **Referral Generation:** Generates questions to develop a structured, non-transactional approach for encouraging client referrals.
* **Acceptance Criteria & Test Cases:**
    * **Test Case 1: Testimonial Collection**
        * **Given:** The user selects "Testimonial Collection."
        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions about timing and method (e.g., "At what point in the offboarding process is a client happiest and most likely to give a great testimonial?", "How can we frame the request so it's easy for them to say yes?").
    * **Test Case 2: Referral Generation**
        * **Given:** The user selects "Referral Generation."
        * **When:** The agent is prompted to generate questions.
        * **Then:** The output must include questions to explore a formal but authentic system (e.g., "How can we make it easy for past clients to refer us?", "Is there a way to thank clients for referrals that aligns with our brand's non-corporate feel?").