size = 40x32
position = -gravity southeast -geometry +15+15

TARGETS = ../demo.jpg ../escape.jpg
all: $(TARGETS)

%.png: %.svg
	convert -background none -size $(size) $< $@

../%.jpg: %.jpg play.png
	convert $+ $(position) -composite $@
../escape.jpg: escape.jpg play2.png
	convert $+ $(position) -composite $@

play2.svg: play.svg
	perl -pe 's/\b((fill|stroke)-opacity=)"[\d\.]*"/\1"0.7"/' $< >$@

clean:
	$(RM) *.png play2.svg $(TARGETS)

%.jpg: %-sddefault.jpg
	convert $< -crop 640x360+0+60 -resize 50% $@
