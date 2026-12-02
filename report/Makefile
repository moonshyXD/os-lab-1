MAIN   = report
LATEX ?= xelatex
FLAGS  = -interaction=nonstopmode -halt-on-error

$(MAIN).pdf: $(MAIN).tex preamble.tex titlepage.tex $(wildcard inc/*)
	$(LATEX) $(FLAGS) $(MAIN).tex
	$(LATEX) $(FLAGS) $(MAIN).tex

xelatex:
	$(MAKE) LATEX=xelatex

clean:
	rm -f *.aux *.log *.out *.lol *.toc *.fls *.fdb_latexmk *.synctex.gz

.PHONY: xelatex clean
