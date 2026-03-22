# KPI-Navigator-
Interactive Python tool for offshore wind tender KPI assessment, covering EU rules and selected country-specific criteria.

How the code works

This project is an interactive Python toolbox for offshore wind tender assessment. It starts by loading helper functions for user input, validation, scoring, and formatted output, then defines the KPI menus and legal reference links used throughout the workflow. Each criterion is handled by its own function, which asks the user targeted questions, checks whether the required evidence or conditions are met, and returns a structured result with the KPI name, status, missing items, and score. A safe execution layer then runs the selected criteria and collects the outputs into final summary tables.

Module A

Module A is the general readiness mode. In this mode, the user selects any of the 12 EU criteria from Commission Implementing Regulation (EU) 2025/1176, either individually or all at once. The toolbox then evaluates the selected criteria one by one, explains the requirements in simpler terms, asks the user whether the necessary documents or conditions are in place, and produces a final table showing whether each KPI is completed or incomplete, together with what is still missing.

Module B

Module B is the auction-specific mode. Here, the user first selects a country pathway, currently Netherlands or Denmark, and the toolbox loads the relevant tender-derived criteria for that country. The user then decides which criteria should be treated as pre-qualification checks and which should be treated as award criteria. For award criteria, the user can assign weights and a maximum point total, and the toolbox converts the criterion results into weighted award points. In the Netherlands pathway, both pre-qualification and scored award criteria are supported, while in the Denmark pathway the non-price criteria are treated as access requirements only, with the strike price recorded for reference but not scored. The final output shows eligibility to participate and, where applicable, the calculated award points.
