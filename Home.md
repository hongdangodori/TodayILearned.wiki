# Today I Learned
* 1의 예시와 2의 예시를 비교했을 때 1의 예시보다 2의 예시가 compile 시간이 2000ms 정도 오래걸린다.
1. 
***
schemaID = bypassJson[ByPassLogKeys.schemaID] as? Int64 ?? schemaDataBrokenValue
***

2. 
***
`schemaID = schemaDataBrokenValue`</br>
`if let schemaIDValue = bypassJson[ByPassLogKeys.schemaID] as? Int64 { `</br>
    `schemaID = schemaIDValue`</br>
`}`</br>
***
