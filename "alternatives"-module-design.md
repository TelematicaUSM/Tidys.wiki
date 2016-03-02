Messages
========

-   `alternatives.launch`
-   `alternatives.spread`
-   `alternatives.show`
-   `alternatives.answer`
-   `alternatives.update`
-   `alternatives.results`
-   `alternatives.close.teacher`
-   `alternatives.close.students`
-   `alternatives.close.clients`

|    message     | channel | direction |         wrapper          |           arguments           |
| -------------- |:-------:|:---------:|:------------------------:|:-----------------------------:|
| launch         |    w    |  server   |            -             |         question_data         |
| spread         |    d    |     -     | `message.filter.student` | question_data, db_document_id |
| show           |    w    |  client   |            -             |      question_data-answer     |
| answer         |    w    |  server   |            -             |          alternative          |
| update         |    d    |     -     | `message.filter.teacher` |               -               |
| results        |    w    |  client   |            -             |          percentages          |
| close.teacher  |    w    |  server   |            -             |               -               |
| close.students |    d    |     -     | `message.filter.student` |               -               |
| close.clients  |    w    |  client   |            -             |               -               |

![Image that shows the design of the "alternatives" module.](http://www.aa.cganterh.net/github_images/alternatives_design.svg)

![Image that shows the design of the "alternatives" module.](http://www.aa.cganterh.net/github_images/alternatives_design.jpg)