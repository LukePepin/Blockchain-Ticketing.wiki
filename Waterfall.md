## Introduction

Software development methodologies are the ways programmers design and implement computer programs in a clear concise and effective manner. Following methodologies has become the industry standard for software engineering projects it lays out the complicated task that is software development in a structured sequence of events that guide developers through project development. There are many types of software development methodologies, all with their own individual strengths and weaknesses. One of the earliest methiodides is the waterfall method which looks as project development as a linear sequence of events where the previous event must be completed before the next can begin. In this paper I will explore the philosophy of waterfall style of development, its strengths, weaknesses, industry use cases, and its potential application for our team’s design project.

## History

Waterfall development is commonly believed to be the oldest methodology of software development. In 1970 Dr. Winston Royce formally introduced the method to manage large software projects, however it had a long history of being used in manufacturing and industrial projects. [Waterfall Model] It was built around 3 core principles, those being:

1. **Sequential structure:** The waterfall method divides the project into sequential phases. This means that if you are on a certain stage in your project you cannot move onto the next one until the current one is done. While in theory, each phase is completed before moving on to the next, Royce acknowledged that revisiting earlier phases is sometimes necessary, but waterfall lacks built-in mechanisms to handle such changes efficiently.
2. **Minimal customer involvement:** There are only two times in waterfall development where the customer is involved, the beginning where the project is outlined and the end of development where the customer is consulted to make sure their needs are met.
3. **Documentation:** In the waterfall method all project requirements, development processes, and the final output are clearly documented in detail. This principle is a byproduct of the distinct lack of customer involvement. Since the customer is consulted so little, every problem and solutions need to be clearly documented so it can be presented to the customer at the end of development. [*Abraham*]

These principles were very applicable to most projects at the time of the waterfall methods creation, but in modern day software development a lot of these ideas are viewed as obsolete [*Sirkovsk&yacute*].

In modern development sequential structures are rarely used as in modern projects the goals and needs of the development team often change over time as the project is implemented. New needs are uncovered and goals shift, meaning the core “phases” the waterfall process outlined are often repeated, iterated on, and changed. Also, in modern development it is rare for the customer not to be involved in the development process. Usually, developer teams are constantly receiving feedback from their customers about new features that can be added and revisions to the original idea. In a modern setting  the lack of iterative feedback often results in the final product deviating from the customer's true, evolving needs.

## Development Process

As stated previously the waterfall style of development sets up a linear process of phases to outline project development, while everyone has a different interpretation of what the phases exactly are, here is an overview of the commonly agreed upon structure according to tech target:

1. **Requirements/Analysis:** The project requirements are given to the development team, this includes the goal of the project, the deadline, and any guidelines. In traditional waterfall style development this is really the only time the development team gets any input from the customer until the end of the development process when the team. There requirements are then analyzed by the development team and the appropriate budget, technologies used, and timeline are all decided on before proceeding.
2. **Coding/Implementation:** After the project is fully outlined code is ready to be written. This stage traditionally takes the longest as it is where all the code is written, features are implemented, and a minimal final product is created.
3. **Testing:** This phase is relatively self-explanatory, the code written in the previous stage is rigorously tested. Ideally the only changes to the codebase made in this phase are minor debugging changes, but if large problems occur it is possible for the coding stage to be revisited and large portions of the codebase to be rewritten.
4. **Deployment:** The project is deployed to the customer in a live environment. At this point al of the customers’ needs should be met and the product should be complete and fully functional.
5. **Maintenance:** The project is maintained after its deployment. Typically, a large portion of the development team is moved on to another project while a small group continues to maintain the project. This can come in the form of patches or new versions, but the core product stays generally the same. The smaller team size during the this phase can really slow production down especially when changes require revisiting earlier phases of the project. Furthermore, because Waterfall relies on comprehensive documentation, any inconsistencies or gaps in the original records can lead to confusion during the maintenance process. [*Lutkevich*]

## Industry Uses

A successful example of waterfall development being used in industry is NASA’s development process. NASA uses their own variation of the waterfall method that allows for a little more flexibility than the previously outlined version but still adheres to the core principles of waterfall development. [*NASA*]

The reason NASA uses this model so successfully is because it fits their project needs very well. NASA’s aerospace problems often have a predictable nature, that require a very structured way to solve the problems. In these industries, requirements are typically well-defined from the outset, and any changes during development can have significant consequences. The linear progression of Waterfall allows for thorough documentation and testing at each stage, ensuring that each phase is fully completed and verified before moving to the next.

While Waterfall has seen success in industries like aerospace, it has proven less effective in fields where rapid changes are common, such as software startups and mobile app development. In these environments, customer needs and technological innovations evolve quickly, requiring constant adaptation. Companies in these sectors often favor Agile or Scrum methodologies, which prioritize continuous customer involvement, regular feedback loops, and the flexibility to make changes mid-development. The rigid, sequential nature of Waterfall makes it difficult to pivot or respond to unforeseen challenges, which is why it is less common in these industries.

## Application in our Project

Waterfall style development is not very suitable for our project mostly because it doesn’t allow for flexibility after development begins. In our case case, we are still learning about blockchain technology, which means we’ll likely encounter new challenges and need to adjust as we progress through the project. Waterfall style development doesn’t leave a lot of room for these kinds of adjustments to be made thus we would have to foresee all of challenges we will face learning a new technology, which just isn’t possible.

## Citations

- Lutkevich, B., & Lewis, S. (2022, November 14). What is the waterfall model? - definition and guide. Software Quality. https://www.techtarget.com/searchsoftwarequality/definition/waterfall-model
- Abraham, Max. “Waterfall Methodology – Ultimate Guide.” Management.Org, 2 Mar. 2023, management.org/waterfall-methodology.
- Sirkovsk&yacute;, Marek. “The Waterfall Methodology Is Always Bad.” Medium, Medium, 29 Feb. 2020, mareks-082.medium.com/the-waterfall-methodology-is-always-bad-a4ece5f61e39.
- NASA Systems Engineering Processes and Requirements, explorers.larc.nasa.gov/2023APPROBE/pdf_files/NASA02. NPR 7123.1C NASA Systems Engineering Processes and Requirements.pdf. Accessed 29 Sept. 2024.
- “Waterfall Model - Software Engineering.” GeeksforGeeks, 12 July 2024, www.geeksforgeeks.org/waterfall-model/.