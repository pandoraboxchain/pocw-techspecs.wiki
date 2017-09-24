# General Workflow

1. Client software uploads data entity files (data + metadata) to IPFS
2. Data entity creation is performed by calling method of the main Pandora smart contract (`createDataset`, `createKernel`) 
3. Smart contract checks sufficiency of PAN deposit (anti-spam protection) and creates new DataEntity contract ancestor, adding it address to existing list of data entity contracts in blockchain
4. Smart contract fires `kernelCreated` and `datasedCreated` events.

![Data Entity Creation Sequence](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/pandoraboxchain/techspecs/master/sequence_data_entity_creation.plantuml)

# Protection from Possible Attacks

1. Spam with failed data. Protection: deposit amount, lost by the client

# Data Entity Description Packages

## Kernel

- IPFS address of neural network architecture file in JSON format (exported from Keras)
- IPFS address of neural network weights file in HDF5 format (exported from Keras)
- Used Keras version + supported hardware?
- Computation complexity (no of operations for one set of input data)
- Input data matrix dimension
- Small deposit amount in PAN tokens proportional to neural network complexity that is rewarded to validating nodes
- Marketing information for dApp market (text, images, samples, references etc)
- Price for the usage of kernel

## Dataset

- IPFS address of dataset in HDF5 file format
- Pointer in HDF5 file to target data root node
- Dimension of data array
- Number of samples
- Small deposit amount in PAN tokens proportional to neural network complexity that is rewarded to validating nodes
- Marketing information for dApp market (text, images, samples, references etc)
- Price for the usage of dataset
