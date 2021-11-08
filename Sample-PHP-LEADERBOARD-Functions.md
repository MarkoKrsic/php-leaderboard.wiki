# Lookup Rank of Player X of Total Players.

## Rank:X of Total:Y scores/players

`red = new Leaderboard('scores');`

`result = $red->scoreAndRankFor($name);`

`total =  $red->totalMembers();`

`"Rank: ".$result['rank']." of ".$total;` 

## Top X Players/Scores/Ranks 
###  `const DEFAULT_PAGE_SIZE = 5;' in 'Leaderboard.php` equals 5 results/page. 
#### Set `DEFAULT_PAGE_SIZE = 10` for Top 10 results and so forth...

`red = new Leaderboard('scores');`

`total =  $red->leaders(1);`

`traverseArray($total);`

`{ `
        `// Loops through each element. If element again is array, function is recalled. If not, result is echoed.`

        `foreach($array as $key=>$value)`

        `{  `

                `if(is_array($value))`

                `{echo "\n"; `

                        `traverseArray($value); `

                `}else{`

                        `echo $key."|".$value."\n"; `

                `} `

        `}`
`}`





