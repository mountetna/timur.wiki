A "manifest" is a request for data. In this case we request data from Timur by writing a script (manifest); Timur fills this manifest and returns a consignment of data.

# Manifest basics

The basic form of a Manifest is a set of variable/expression pairs:
    @var1 = expression1
    @var2 = expression2
    @var3 = expression3

Each "expression" is a valid expression in Timur's scripting language (TimurLang).

Let's take a look at an example manifest for some clarity:

    @immune_fraction_by_sample = table(
      [ 'sample', [ 'patient', '::has', 'experiment' ] ],
      [
        sample_name: [ 'sample_name' ],
        experiment_name: [ 'patient', 'experiment', 'name' ],
        cd45_count: [ 'population',
          [ 'name', '::equals', 'CD45+' ],
          [ 'stain', '::equals', 'sort' ],
          '::first', 'count' ],
        live_count: [ 'population',
          [ 'name', '::equals', 'Live' ],
          [ 'stain', '::equals', 'sort' ],
          '::first', 'count' ]
      ]
    )
    @category = @immune_fraction_by_sample$experiment_name 
    @height = @immune_fraction_by_sample$cd45_count / @immune_fraction_by_sample$live_count