Welcome to the fabric-common-chaincode-node wiki!

## Notes
- the main chaincode js file will be put to under `/usr/local/src` directory of chaincode docker image. No hints for chaincode name
- contract name: defined in subclass of Contract constructor of Contract API
        ``` super(contractName) ```
  - Not related to the js source file name