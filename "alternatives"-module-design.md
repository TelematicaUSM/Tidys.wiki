Messages
========

-   `alternatives.launch`
-   `alternatives.spread`
-   `alternatives.show`
-   `alternatives.answer`
-   `alternatives.update`
-   `alternatives.results`
-   `alternatives.results.show`
-   `alternatives.results.hide`
-   `alternatives.close.teacher`
-   `alternatives.close.students`
-   `alternatives.close.clients`

|    message     | channel | direction |         wrapper          |           arguments           |
| -------------- |:-------:|:---------:|:------------------------:|:-----------------------------:|
| launch         |    w    |  server   |            -             |         question_data         |
| spread         |    d    |     -     | `message.filter.course`  | question_data, db_document_id |
| show           |    w    |  client   |            -             |      question_data-correct_answer|
| answer         |    w    |  server   |            -             |          alternative          |
| update         |    d    |     -     | `message.filter.teacher` |               -               |
| results        |    w    |  client   |            -             |          percentages          |
| results.show   |    w    |   both    |  `message.filter.user`   |               -               |
| results.hide   |    w    |   both    |  `message.filter.user`   |               -               |
| close.teacher  |    w    |  server   |            -             |               -               |
| close.students |    d    |     -     | `message.filter.student` |               -               |
| close.clients  |    w    |  client   |            -             |               -               |

![Image that shows the design of the "alternatives" module.](https://www.aa.cganterh.net/github_images/alternatives_design_v2.svg)

![Image that shows the design of the "alternatives" module.](https://www.aa.cganterh.net/github_images/alternatives_design.jpg)