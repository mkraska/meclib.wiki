This page shows the steps to create an MC input. Based on the [official STACK documentation on MC input](https://docs.stack-assessment.org/en/Authoring/Multiple_choice_questions/). Nothing below is specific to Meclib. Yet it might be helpful.

An example is **FBD 01** in the [[Demo Moodle Course]].

The procedure described here works for inputs with a single correct choice.

### Question variables

    XX_mcq: [
      [1, true, "display"],
      [2, false, "display2" ],
      [3, false, "display3" ]
    ];
    XX: mcq_correct(XX_mcq)[1];

- `XX` is the base name of the input and takes the value of the correct option.
- `XX_mcq` is the definition of the options, which of them is correct and how to display them. This goes to the **model solution** field of the mcq input field. The first entry in each option is the so called **value**. It should match the position of the entry in the list.

### Question text

As usual, a set of input, validation and feedback is allocated:

    Select the correct answer: [[input:S_XX]] [[validation:S_XX]], [[feedback:XX]]

### Input `S_XX`

There are three options for MC input:

- Drop down list<br><img width="476" alt="image" src="https://user-images.githubusercontent.com/12987918/199463545-687ff5ab-72c9-44ff-b502-4db64706b8c1.png">
- Radio buttons <br><img width="276" alt="image" src="https://user-images.githubusercontent.com/12987918/199464278-5a7ea7e5-0270-420d-8234-656e6b1c8753.png">
- Checkbox (list). This must be used if more than one option is correct. Note that this wiki page assumes that only one option is correct.<br><img width="306" alt="image" src="https://user-images.githubusercontent.com/12987918/199463774-df4494a0-afea-4a84-86d3-b2f043e73e69.png">


| Option                | value     |
| :---                  | :---            |
| Input type            | `drop down list` |
| Model solution        | `XX_tans`       |
| Student must validate | `No`            |
| Show validation       | `No`            |

### Potential response tree `XX`

| Option         | value     |
| :---           | :---      |
| PRT feedback style    | `compact` |
| Answer test | `AlgEquiv` |
| SAns | `S_XX` |
| TAns | `XX` |

### General feedback

    The correct solution is{@XX_mcq[XX][3]@}.

`XX` is the value of the correct solution and is used to extract the correct option list. The third entry of that list is the text to display.

