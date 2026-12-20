The database for 12-tetrahedra census of orientable cusped hyperbolic 3-manifolds
=================================================================================

This repository stores the manifold database of a complete census of
all 1686304 orientable cusped hyperbolic 3-manifolds whose minimal ideal triangulations consist of 12 tetrahedra, 
and includes the source code for the Python module :code:`snappy_12_tets` which packages them up for use in SnapPy.

To install this package, do::

  python -m pip install --upgrade snappy_12_tets

or, if you are using SageMath::

  sage -pip install --upgrade snappy_12_tets

The above command should be able to automatically install the preliminaries, the 1.4 version of :code:`snappy_manifolds` and the 2.00 version of :code:`snappy_11_tets`, if they are not readily installed.

To use this module with SnapPy, you need to have SnapPy version 3.3.3 or later installed. You can check your SnapPy version with::

  >>> import snappy
  >>> snappy.__version__
  '3.3.3'

If you have an older version of SnapPy, you can upgrade it with::

  python -m pip install --upgrade snappy

or, if you are using SageMath::

  sage -pip install --upgrade snappy

With the above setup, simply importing :code:`snappy` will automatically import :code:`snappy_12_tets` and make the extended census available in SnapPy. The extended census can then be accessed via SnapPy's :code:`Manifold` class. 
For example::

  >>> m = snappy.Manifold('o12_1234567')
  >>> m.triangulation_isosig()
  'mLLvwMMQQcdhggihjkllklhsdggrnqilokg_BaaB'

  >>> m = snappy.Manifold('o12_1234567(8,9)')
  >>> m.triangulation_isosig()
  'mLLvwMMQQcdhggihjkllklhsdggrnqilokg_BaaB(8,9)'

The iterator for all manifolds in this module, along with those in :code:`snappy_manifolds`, is :code:`snappy.OrientableCuspedCensus`. 
For example::

  >>> len(snappy.OrientableCuspedCensus)
  2404296
  >>> len(snappy.OrientableCuspedCensus(tets=12))
  1686304

  >>> for M in snappy.OrientableCuspedCensus(tets=12)[-9:-6]: print(M, M.volume()) 
  o12_1686295(0,0)(0,0) 12.1792992769158
  o12_1686296(0,0)(0,0) 12.1792992769158
  o12_1686297(0,0) 12.1792992769158

  >>> for M in snappy.OrientableCuspedCensus(tets=12, num_cusps=2)[-3:]: print(M, M.volume(), M.num_cusps())
  o12_1686300(0,0)(0,0) 12.1792992769158 2
  o12_1686301(0,0)(0,0) 12.1792992769158 2
  o12_1686302(0,0)(0,0) 12.1792992769158 2

The raw source for the tables are in::
  
  manifold_src/original_manifold_sources

stored as plain text CSV files for the potential convenience of other
users. The triangulations themselves are stored in the "isosig" format
of Burton, as described in the appendix to `this paper
<http://arxiv.org/abs/1110.6080>`_ with an added "decoration" suffix
that describes the peripheral framing.
