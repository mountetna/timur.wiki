The main source of data for Timur is Magma, Mount Etna's data warehouse.

## The Browser

The most basic view of a record that Timur will present a list of all the attributes on a record. Sometimes these attributes will be grouped into panes for legibility:
[[images/browse.png]]

Projects in Magma have a data hierarchy, e.g.:

    Project
      Sample
        Exome
          Mutation
          CNA

Timur allows you to browse the data hierarchy for a project by presenting a view of a model/record. There is a single record in the Project model that is the root of the data tree. Usually you will begin browsing here.

