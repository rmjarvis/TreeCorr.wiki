As described in the README.md file, the same functionality that you have from the `corr2` executable is available in python via the `treecorr.corr2` function:

    import treecorr
    config = treecorr.config.read_config(config_file)
    config['file_name'] = file1.dat
    config['g2_file_name'] = file1.out
    treecorr.corr2(config)

However, this isn't exactly a huge improvement over using the executable itself.  Basically, it allows for an alternative way to set the configuration parameters, but not much beyond that.  The utility of the python module becomes more apparent if we drill down one level and see what the `corr2` function is doing.  

The full general version of the function is pretty involved, since it checks for all the different possible inputs and outputs and does the appropriate thing.  But lets distill out just a simple shear-shear auto-correlation of a single file and see how that would work:

    file_name = 'input.dat'
    cat = treecorr.Catalog(file_name, config)
    gg = treecorr.G2Correlation(config)
    gg.process(cat1)
    out_file_name = 'g2.out'
    gg.write(out_file_name)

If you would rather not write the results to an output file, but maybe plot them up or do some further calculation with them, you can access the resulting fields directly as numpy arrays:

    xip = gg.xip            # The real part of xi+
    xim = gg.xim            # The real part of xi-
    logr = gg.logr          # The nominal center of each bin
    meanlogr = gg.meanlogr  # The mean <log(r)> within the bins
    varxi = gg.varxi        # The variance of each xi+ or xi- value
                            # taking into account shape noise only

See the doc string for `G2Correlation` for other available attributes.  (Type `help(G2Correlation)`.)

You can also bypass the I/O on the input side as well.

    x = numpy.array(x_values)    # These might be the output of
    y = numpy.array(y_values)    # some calculation...
    g1 = numpy.array(g1_values)
    g2 = numpy.array(g2_values)

    cat = treecorr.Catalog(x=x, y=y, g1=g1, g2=g2)

See the doc string for `Catalog` all the possible input arguments to construct a `Catalog` directly.

You can do a cross-correlation between two sets of galaxies very similarly:

    cat1 = treecorr.Catalog(...)
    cat2 = treecorr.Catalog(...)
    gg = treecorr.G2Correlation(config)
    gg.process(cat1, cat2)

Furthermore, each of `cat1` and `cat2` can be lists, in which case it will do all the possible combinations.

The other kinds of correlations each have their own class, all of which are subclasses of `BinnedCorr2`, which isn't usable directly, but you can look at the doc string of that for some more information about how to construct the derived classes without using a config dict.  There are some required parameters, but you can pass them as kwargs rather than put them in a dict.

The various Correlation classes are:

    G2Correlation  # shear-shear  (e.g. cosmic shear)
    N2Correlation  # count-count  (normal LSS correlation)
    K2Correlation  # kappa-kappa  (or any other scalar field)
    NGCorrelation  # count-shear  (i.e. <gamma_t>(R))
    NKCorrelation  # count-kappa  (i.e. <kappa>(R))
    KGCorrelation  # kappa-gamma

You should see their doc strings for details, but they all work similarly.  For the last three, there is no auto-correlation option.  Just the cross-correlation.

For the N2 correlations, the raw calculation is not sufficient to produce the real correlation function.  You also need to account for the survey geometry (edges, mask, etc.) by running the same calculation with a random catalog (or several) that have a uniform density, but the same geometry.

    data = treecorr.Catalog(...)
    rand = treecorr.Catalog(...)
    dd = treecorr.N2Correlation(config)
    dr = treecorr.N2Correlation(config)
    rr = treecorr.N2Correlation(config)
    dd.process(data)
    dr.process(data,rand)
    rr.process(rand)
    xi, varxi = dd.calculateXi(rr,dr)

This calculates xi = (dd-2dr+rr)/rr for each bin.  This is the Landy-Szalay estimator, which is the most widely used estimator for count-count correlation functions.  However, if you want to use a simpler estimator xi = (dd-rr)/rr, then you can omit the dr parameter.  The simpler estimator is slightly biased though, so this is not recommended.

The NG and NK classes also have a `calculateXi` method to allow for the use of compensated estimators in those cases as well.  They already have a `xi` attribute though, which is the uncompensated estimator.  These correlations do not suffer as much from masking effects, so the compensation is not as required.  However, it does produce a slightly better estimator if you are able to use a random catalog.