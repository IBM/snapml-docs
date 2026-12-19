Overview
########

Snap ML is a library for Machine Learning. The following models currently are supported:

.. hlist::
   :columns: 1

   * :doc:`logistic_regression` (classification)
   * :doc:`linear_regression` (regression)
   * :doc:`support_vector_machine` (classification)
   * :doc:`decision_trees` (regression, classification)
   * :doc:`random_forests` (regression, classification)
   * :doc:`isolation_forest` (anomaly detection)
   * :doc:`boosting_machines` (regression, classification)
   * :doc:`batched_tree_ensembles` (regression, classification)
   * :doc:`multioutput_calibrated_classifier` (classification)

.. toctree::
   :maxdepth: 1
   :hidden:

   self
   installation
   examples
   release_notes

.. toctree::
   :caption: Models
   :maxdepth: 1
   :hidden:

   logistic_regression
   linear_regression
   support_vector_machine
   decision_trees
   random_forests
   isolation_forest
   boosting_machines
   batched_tree_ensembles
   multioutput_calibrated_classifier

.. toctree::
   :caption: Preprocessing
   :maxdepth: 1
   :hidden:

   one_hot_encoder
   k_bins_discretizer
   normalizer
   ordinal_encoder
   target_encoder
   label_encoder
   simple_imputer

.. toctree::
   :caption: Graph Toolkit
   :maxdepth: 1
   :hidden:

   graph_preprocessor

.. toctree::
   :caption: Additional Functions
   :maxdepth: 1
   :hidden:

   model_import
   pipeline_export
