Provide information about how to customize `biblatex`.
```latex
\usepackage[			% use biblatex for bibliography
	backend=biber,		% - use biber backend (bibtex replacement) or bibtex
	style=authoryear,	% - choose style, see e.g.:
	natbib=true,		% - allow natbib commands
	% dashed=false,         % - ensures duplicate author mentions
	hyperref=true,	        % - activate hyperref support
	backref=false,	        % - activate backrefs
	alldates=year,          % Only show year (not month)
        urldate=long,		% - display type for dates
	uniquename=false,     % - remove first names
	uniquelist=minyear,
	maxnames=3,%
	minnames=1,%
	maxbibnames=10,%
	minbibnames=3,%
	maxcitenames=2,%
	mincitenames=1%
]{biblatex}
```