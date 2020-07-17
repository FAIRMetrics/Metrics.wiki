# The Evaluator

The FAIR Evaluator is a Ruby on Rails application that acts as:

1) a registry of FAIR MI Tests (only "Generation 2" - automatable - tests)
2) an editor for "Collections" of tests, that make-up the workflow of a full Evaluation
3) the workflow orchestration engine itself that executes all tests in a Collection.

## Interface definition

The Evaluator interface is published as an [openAPI/Swagger v3](https://swagger.io/specification/) document, and can be retrieved by calling the base URL of the Evaluator deployment, followed by /interface.  [This is the interface for the publicly-accessible Evaluator](https://w3id.org/FAIR_Evaluator/interface).  The interface is also registered in the [smartAPI Registry](https://smart-api.info/registry) for easy exploration.

## Evaluator API Documentation

The full API of the evaluator is described on its [GitHub page](https://github.com/FAIRMetrics/Metrics/tree/master/MetricsEvaluatorCode/Ruby/fairmetrics), together with runnable code examples.


## Public Deployment

There is a [publicly accessible deployment](https://w3id.org/AmIFAIR) of the FAIR Evaluator hosted by the [Dumontier Lab](https://www.maastrichtuniversity.nl/michel.dumontier) at the University of Maastricht [Institute of Data Science](https://www.maastrichtuniversity.nl/research/institute-data-science), with a [Front-end in angularJS](https://github.com/FAIRsharing/FAIR-Evaluator-FrontEnd), designed by [Dominique Batista](https://eng.ox.ac.uk/people/dominique-batista/), and served by [FAIRsharing](https://fairsharing.org/) that gives easy access to all functionality.

A commercial fork of The Evaluator is available from [FAIR Data Systems](http://fairdata.systems/), Madrid, Spain.