This page shows the steps to create an MC input. Based on the [official STACK documentation on MC input](https://docs.stack-assessment.org/en/Authoring/Multiple_choice_questions/).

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

- Drop down list
- Radio buttons
- Checkbox (list). This must be used if more than one option is correct. Note that this wiki page assumes that only one option is correct.

| Option         | value     |
| :---           | :---      |
| Input type     | `drop down list` |
| Model solution | `XX_tans` |
| Student must validate | `No` |
| Show validation | `No` |

### Potential response tree `XX`

| Option         | value     |
| :---           | :---      |
| PRT feedback style    | `compact` |
| Answer test | `AlgEquiv` |
| SAns | `S_XX` |
| TAns | `XX` |

### General feedback

   The correct solution is {@XX_mcq[XX][3]@}.

`XX` is the value of the correct solution and is used to extract the correct option list. The third entry of that list is the text to display.

