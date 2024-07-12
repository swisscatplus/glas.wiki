<div align="center">
  <a href="https://github.com/swisscatplus/task-scheduler">
    <img src="https://images.squarespace-cdn.com/content/v1/6012a0a1f4c67c587a8eff67/d7731755-2fa3-4548-bf1e-5a25182d67ae/Combined+Logo+CAT-ETH-EPFL+%282%29.png?format=1500w" alt="Logo" height="80">
  </a>

  <h1 align="center">GLAS - Git-based Lab Automated Scheduler or Get Lab Automation Simplified</h1>

  <p align="center">
    In this wiki, you will find all the necessary documentation to understand and use GLAS in your laboratory.
    <br />
    <a href="https://github.com/swisscatplus/glas"><strong>Explore the code »</strong></a>
    <br />
    <br />
    <a href="https://github.com/swisscatplus/glas/issues">Report Mistake</a>
    ·
    <a href="https://github.com/swisscatplus/glas/issues">Request Feature</a>
  </p>
</div>

## What is GLAS?

GLAS _(Git-based Lab Automated Scheduler or Get Lab Automation Simplified)_ is a laboratory automation scheduler that can be tailored to any environment. The fundamental idea behind this architecture is high versatility, allowing the implementation of GLAS is both partially and fully automated experimental science laboratories. By offering an open-source scheduling environment, our aim is to foster the development of accessible and adaptable laboratory automation solutions within the scientific community.

[Here is the paper](https://doi.org/10.26434/chemrxiv-2024-bf0bq-v2) describing the reasons behind the development of GLAS.

## What is GLAS for?

GLAS is designed to do the following:
- Interface any kind of equipment or program accessible via an API or a Python SDK.
- Executing multiple tasks at the same time, utilizing multi-threading capabilities.
- Save all progress in a database allowing the making of statistic.
- Capable of being implemented in numerous laboratory layouts.

## What problem does GLAS solve?

Laboratory automation is becoming a central aspect of modern chemistry and more generally of experimental and digital sciences. Automation enables the generation of data at a faster rate reduces the likelihood of human error, and introduces automatic sample control sequences, thereby enhancing the systematicity of data acquisition.

When the need of high experiment throughput arise, transferring plates, molecule synthesis, and analytics become very challenging for humans. Thus the proposition of GLAS.

## How does GLAS accomplish its goal?

GLAS does this by:
- Accepting new tasks that maps to a predefined workflow involving various equipment with optional argument, and execute them in a thread.
- Logging actions during the execution to trace back any error that might have been raised.
- Recovering from execution error through the manual action of an operator to continue a paused task.
- Having the possibility to embed all communication system that supports Python.

## Cite this work
```bib
@article{glas,
	title = {GLAS : An open-source easily expandable Git-based Scheduling Architecture for integral Lab Automation},
	url = {https://chemrxiv.org/engage/chemrxiv/article-details/668fe32ec9c6a5c07af92c00},
	doi = {10.26434/chemrxiv-2024-bf0bq-v2},
	shorttitle = {GLAS},
	publisher = {{ChemRxiv}},
	author = {Cousty, Jean-Charles and Cavagna, Tanguy and Schmidt, Alec and Mariano, Edy and Villat, Keyan and Miéville, Pascal}
}
```

Learn more about [the requirements](https://github.com/swisscatplus/glas/wiki/1.-Requirements) and [how to install it](https://github.com/swisscatplus/glas/wiki/2.-Installation)