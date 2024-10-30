## Summary

Although not as widely used as other software development methodologies like Scrum, Agile, or Waterfall due to their broader application and market, the Spiral Model is particularly well suited for projects involving significant risks. It offers a structured way to tackle the development process with a focus on risk mitigation. Software developers using the Spiral Model must carefully determine the appropriate amount of effort for each phase of development, especially testing, which should be conducted until the total risk is minimized. This iterative approach ensures that the necessary effort is applied based on the project's risk factors.

#### When was the Methodology Introduced?

The Spiral Model was first introduced in 1986 by Barry Boehm in his paper, "A Spiral Model of Software Development and Enhancement." It was designed to integrate risk management into a systematic and iterative approach to software development. The model emphasizes continuous risk assessment and resolution throughout each phase of the project. This approach allows for frequent revisions based on feedback, ensuring that risks are addressed early and continuously throughout the lifecycle of the project.

## Overview

The Spiral Model can be visualized as a spiral diagram, divided into four key phases that repeat with each iteration, completion of the four phases, allowing for continuous refinement and risk management:

1. **Determining Objectives**: The project’s goals, requirements, and constraints are identified. There must be clear objectives set for the iteration and a game plan of how to finish the iteration.
2. **Identifying and Resolving Risks**: Once the objectives are established, potential risks are identified, analyzed, and prioritized. Solutions to mitigate these risks are drafted, which may include specification-oriented, prototype-oriented, simulation-oriented, automatic transformation-oriented, or other approaches
3. **Development and Test**: This is the actual development of the product takes place. This involves coding, testing, and validating whether it works to ensure the product meets the set objectives for this iteration.
4. **Planning the Next Iteration**: Based on feedback and the results of the current cycle, the plan for the next iteration is developed. This phase involves reviewing progress, updating objectives, and determining the next steps based on what was learned.

![](https://upload.wikimedia.org/wikipedia/commons/e/ec/Spiral_model_%28Boehm%2C_1988%29.svg "Spiral Model (Boehm, 1988)")

These four phases are essential for managing the project, but they rely on six key project invariants:

+ The requirements are known in advance of implementation.
+ The requirements have no unresolved, high-risk implications, such as risks due to cost, schedule, performance, safety, user interfaces, organizational impacts, etc.
+ The nature of the requirements will not change very much during development or evolution.
+ The requirements are compatible with all the key system stakeholders’ expectations, including users, customer, developers, maintainers, and investors.
+ The right architecture for implementing the requirements is well understood.
+ There is enough calendar time to proceed sequentially.

These invariants ensure that the project remains manageable, with minimal disruptions due to unforeseen changes or risks. They establish a solid foundation for development, making it easier to control costs, schedules, and expectations. In the absence of these conditions, the project could face delays, misalignment with stakeholders, or even failure to meet the intended goals. These invariants also make the Spiral Model flexible, allowing it to accommodate complex, high-stakes projects by maintaining stability and control during development.

#### Perform four basic activities in every cycle

In each cycle of the Spiral Model, four essential activities must be completed:

+ Consider the win conditions of all success-critical stakeholders.
+ Identify and evaluate alternative approaches for satisfying the win conditions.
+ Identify and resolve risks that stem from the selected approach(es).
+ Obtain approval from all success-critical stakeholders, plus commitment to pursue the next cycle.

Omitting or lackluster planning of any of these activities can lead to the wasted effort by pursuing options that may be unacceptable to key stakeholders or are too risky to implement. Therefore, it is crucial to address all these activities thoroughly in each cycle to ensure project success.

## Examples in the Industry

One of the most notable example of the Spiral Model in action is its use by the U.S. Department of Defense (DoD), particularly since 2001 when the DOD adopted Evolutionary Acquisition with Spiral Development (EA/SD) as its preferred approach for developing major weapons systems. This methodology was chosen to make the DOD’s acquisition process more responsive to rapidly changing military needs, technological advancements, and warfighter needs. A standard period of refinement and completion is around two years.

Under the previous method, known as Single Step to Full Capability (SSFC), the DOD would spend years developing a system designed to meet 100% of its performance requirements from the outset. However, EA/SD introduced a more flexible, iterative approach, where initial versions of the system meet a portion of the requirements and are refined over time based on field use and feedback which the DOD found to be more effective than the old methods.

This approach is particularly useful in large-scale, complex projects such as the Ballistic Missile Defense program and upgrades to existing weapons like the F-16 fighter and M-1 tank. By employing the Spiral Model, the DOD is able to introduce new capabilities incrementally, mitigate technical risks, and keep pace with the rapid evolution of technology while managing program costs and timelines more effectively. This flexible, iterative approach allows for the continuous integration of feedback, ensuring that systems are developed in response to real-world needs and evolving threats mitigating the most risks.

## Conclusion

In conclusion, while the Spiral Model is highly effective for complex, high-risk projects with evolving requirements, it may not be suitable for our year-long senior design project which focused on blockchain technology with minimal consideration for risk management. The Spiral Model's iterative and risk-driven approach is designed to manage uncertainty and adapt to changing project dynamics; however, in a blockchain project where the requirements are well-defined, and the risks are relatively low, this methodology may introduce unnecessary complexity and overhead. The iterative cycles of risk assessment and prototyping in the Spiral Model would likely slow down the development process and divert focus from meeting project milestones within the limited time frame. A more streamlined methodology, such as Agile, which we have already accepted to be our methodology, would better serve a blockchain project, where the focus should be on efficient development and execution of predefined tasks rather than managing risk. We have also worked on projects that involved using Agile methodology and found that meeting once a week to flush out details important to development of software to be better applicable. This approach would allow the team to make steady progress and deliver results within the one year timeframe, without the constant iteration and risk analysis.

## Citation

“Spiral Model.” Wikipedia, Wikimedia Foundation, 21 Sept. 2024, en.wikipedia.org/wiki/Spiral_model.

Kumar Pal, Sayan. “Software Engineering | Spiral Model.” GeeksforGeeks, 28 May 2018, www.geeksforgeeks.org/software-engineering-spiral-model/.

“Spiral Model - an Overview | ScienceDirect Topics.” Www.sciencedirect.com, www.sciencedirect.com/topics/computer-science/spiral-model.

“Evolutionary Acquisition and Spiral Development in DOD Programs: Policy Issues for Congress.” Www.everycrsreport.com, www.everycrsreport.com/reports/RS21195.html.

Satellitetoday.com, 2023, interactive.satellitetoday.com/via/april-2023/satellite-vendors-adapt-to-the-dods-new-spiral-acquisition-model. Accessed 30 Sept. 2024.