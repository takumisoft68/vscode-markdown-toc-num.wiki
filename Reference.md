## Azure DevOps

https://docs.microsoft.com/en-us/azure/devops/project/wiki/markdown-guidance?view=azure-devops#anchor-links

> Within Markdown files, anchor IDs are assigned to all headings when rendered as HTML.  
> The ID is the heading text, with the spaces replaced by dashes (-) and all lower case.  
> In general, the following conventions apply:
>
> - Punctuation marks and leading white spaces within a file name are ignored
> - Upper case letters are converted to lower
> - Spaces between letters are converted to dashes (-).

## GitHub

https://gist.github.com/asabaylus/3071099#gistcomment-3163739

> * Convert to lowercase letters
> * Replace each space with '-'
> * Remove punctuations other than "-" and "_"
> * Remove CJK punctuations
```javascript
function GithubId(val) {
	return val.toLowerCase().replace(/ /g,'-')
		// single chars that are removed
		.replace(/[`~!@#$%^&*()+=<>?,./:;"'|{}\[\]\\–—]/g, '')
		// CJK punctuations that are removed
		.replace(/[　。？！，、；：“”【】（）〔〕［］﹃﹄“”‘’﹁﹂—…－～《》〈〉「」]/g, '')
}
```

## GitLab

