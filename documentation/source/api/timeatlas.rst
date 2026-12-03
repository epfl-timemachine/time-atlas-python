TimeAtlas Client
================

The TimeAtlas client provides a Python interface for interacting with the TimeAtlas API.

Main Client Class
-----------------

.. autoclass:: timeatlas.TimeAtlas.TimeAtlas
   :members:
   :undoc-members:
   :show-inheritance:
   :special-members: __init__

RDE Collections
---------------

.. autoclass:: timeatlas.TimeAtlas.RDECollection
   :members:
   :undoc-members:
   :show-inheritance:
   :special-members: __init__

Usage Examples
--------------

Basic Usage
^^^^^^^^^^^

.. code-block:: python

    from timeatlas import TimeAtlas

    # Initialize the client
    client = TimeAtlas(api_url='https://your-timeatlas-instance.com/v1')

    # Fetch a single RDE object
    entity = client.get_single_rde_object('historical-records', 'uuid-here')

Each call to ``get_single_rde_object`` fetches the entity from the API.

Serializing and Validating RDE Collections
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``RDECollection`` groups entities for validation and file-based interchange.

.. code-block:: python

    from timeatlas import RDECollection

    collection = RDECollection([dataset, historical_record, observation])
    collection.validate_data()
    collection.save_rde_to_files("export", overwrite=True)

    restored = RDECollection.read_rde_from_files("export")
