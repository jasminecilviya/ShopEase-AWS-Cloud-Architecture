# Diagram files

The same drawing in four formats. All of them come from one source file, so they cannot drift
apart.

| File | Format | Use |
|---|---|---|
| `shopease-aws-architecture.drawio` | draw.io XML, one page | the editable source |
| `shopease-aws-architecture.svg` | vector | slides, web, any size |
| `shopease-aws-architecture.pdf` | vector | printing, report annexure |
| `shopease-aws-architecture.png` | 2481 × 1200 raster | quick paste into a document |

## Editing

Open app.diagrams.net, choose **File → Open from → Device** and pick the `.drawio` file. Nothing
is locked: every box is a cell, every line is an edge attached to two shapes, so moving an icon
drags its connectors with it.

The shapes are the official AWS Architecture Icon stencils (`mxgraph.aws4.resourceIcon`) and the
group frames use the `mxgraph.aws4.group` stencils, so the drawing matches the icon set AWS
publishes rather than imitating it.

## Read-only viewer

https://tinyurl.com/shopease-aws opens the lightbox viewer. The diagram data is carried inside
the URL, so the link needs no hosting and never expires; it also cannot be revoked, and it shows
the drawing as it was when the link was generated.
