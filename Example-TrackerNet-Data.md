# Example Data
Below is some example data which is returned from each API method

## getPredictionDetailed
```js
{
    information: { code: 'BNK', name: 'Bank', currentTime: '18:11:02' },
    platforms: [
        {
            name: 'Westbound - Platform 5',
            number: '5',
            trackCode: 'TC4710',
            nextTrain: 'false',
            trains: [
                {
                    trainID: '1016334',
                    LCID: '51',
                    setNumber: '057',
                    tripNumber: '9',
                    secondsToStation: '19',
                    timeToStation: '0:30',
                    currentLocation: 'Approaching Bank',
                    destination: 'North Acton',
                    destinationCode: '549',
                    departedTime: '18:12:17',
                    departureInterval: '19',
                    hasDeparted: true,
                    direction: '0',
                    trackCode: 'TC4704',
                    line: 'C',
                    leadingCarNumber: '91139',
                },
                ...
            ],
        },
        ...
    ],
};
```

## getAllLinesStatus Method
```js
[
    {
        id: '0',
        name: 'Bakerloo',
        statusDetails: '',
        status: [
            {
                id: 'GS',
                cssClass: 'GoodService',
                description: 'Good Service',
                isActive: true,
            },
        ],
    },
    ...
];
```

## get PredictionSummary
```js
{
    currentTime: '2021/02/28 18:14:10',
    stations: [
        {
            code: 'BNK',
            name: 'Bank',
            platforms: [
                {
                    name: 'Westbound - Platform 5',
                    code: '0',
                    next: '0',
                    trains: [
                        {
                            setNumber: '032',
                            tripNumber: '7',
                            destinationCode: '547',
                            timeToStation: '2:30',
                            currentLocation: 'At Liverpool Street',
                            destination: '547',
                        },
                        ...
                    ],
                },
                ...
            ],
        },
        ...
    ],
};
```

## getAllStationStatus Method
```js
[
    {
        stationID: '100',
        statusDetails: '',
        stationName: 'Harrow & Wealdstone',
        description: 'No Step Free Access',
        isActive: true,
        cssClass: 'Closed',
    },
    ...
];
```