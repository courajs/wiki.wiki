## List dependencies from `package.json`
`jq ".devDependencies | keys | .[]" < package.json | cut -f 2 -d '"' | sort`