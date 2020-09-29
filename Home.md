The following picture shows how the globe is projected onto the 6 faces of the cube.  It is intended to be printed out, cut along the dotted line and wrapped in a cube.  The meaning of the symbols on each face are:

* face 0 has longitude 0, latitude 0 in its center.  The rest of the faces wind around the cube along the cutout.
* in the top-right is the face number as used in the geoid package
* in the bottom left is the UV axis, indicating the mapping and direction of the U and V coordinates on the plane itself.
* in the middle is the 2D plane projection for that face in a coordinate system where X points towards the viewer, Y points to the left and Z points up. the plus and minus signs indicate that the projection goes along the axis (plus) or in the opposite direction (minus).  The first axis corresponds to the U coordinate and the second to the V coordinate.
* in the thick line in the middle indicates the Hilbert winding of the top-level part for that face.

![Geoid Projections](https://i.imgur.com/RZ10YIG.png)

----

Code to generate the picture above

```racket
#lang racket
(require pict racket/draw)

(define margin 15)
(define text-size 22)
(define small-text-size 14)
(define s 200)

(define (geoid-face-pict face-num
                         plane-projection
                         uv-axis
                         horientation)
  (dc (lambda (dc dx dy)
        (define old-font (send dc get-font))
        (define old-text-foreground (send dc get-text-foreground))
        (define old-pen (send dc get-pen))

        (send dc set-pen (send the-pen-list find-or-create-pen "black" 1 'long-dash))
        (send dc draw-rectangle (+ dx 0.5) (+ dy 0.5) (- s 1) (- s 1))

        (send dc set-text-foreground "firebrick")
        (send dc set-font (send the-font-list find-or-create-font text-size 'default 'normal 'normal))
        
        (let-values ([(fw fh _b _a)
                      (send dc get-text-extent face-num #f #t)])
          (send dc draw-text face-num (+ dx (- s margin fw)) (+ dy margin)))
        
        (send dc set-text-foreground "darkslategray")

        (let-values ([(fw fh _b _a)
                      (send dc get-text-extent plane-projection #f #t)])
          (send dc draw-text plane-projection
                (+ dx (/ (- s fw) 2))
                (+ dy (/ (- s fh) 2))))

        ;; horizontal axis
        (define hcolor (if (equal? (string-ref uv-axis 0) #\u) "teal" "darksalmon"))
        (send dc set-pen (send the-pen-list find-or-create-pen hcolor 2 'solid))
        (send dc draw-lines `((,margin . ,(- s margin))
                              (,(+ margin 50) . ,(- s margin)))
              dx dy)
        (send dc draw-lines `((,(+ margin 50) . ,(- s margin))
                              (,(+ margin 40) . ,(- s margin 5)))
              dx dy)
        (send dc draw-lines `((,(+ margin 50) . ,(- s margin))
                              (,(+ margin 40) . ,(+ (- s margin) 5)))
              dx dy)
        (send dc set-text-foreground hcolor)
        (send dc set-font (send the-font-list find-or-create-font small-text-size 'default 'normal 'normal))
        (define hlabel (string (string-ref uv-axis 0)))
        (let-values ([(fw fh _b _a)
                      (send dc get-text-extent hlabel #f #t)])
          (send dc draw-text hlabel
                (+ dx (+ margin 55))
                (+ dy (- s margin (/ fh 2)))))

        ;; vertical axis
        (define vcolor (if (equal? (string-ref uv-axis 1) #\v) "darksalmon" "teal"))
        (send dc set-pen (send the-pen-list find-or-create-pen vcolor 2 'solid))
        (send dc draw-lines `((,margin . ,(- s margin))
                              (,margin . ,(- s 50 margin)))
              dx dy)
        (send dc draw-lines `((,margin . ,(- s 50 margin))
                              (,(- margin 5) . ,(- s 40 margin)))
              dx dy)
        (send dc draw-lines `((,margin . ,(- s 50 margin))
                              (,(+ margin 5) . ,(- s 40 margin)))
              dx dy)

        (send dc set-text-foreground vcolor)
        (send dc set-font (send the-font-list find-or-create-font small-text-size 'default 'normal 'normal))
        (define vlabel (string (string-ref uv-axis 1)))
        (let-values ([(fw fh _b _a)
                      (send dc get-text-extent hlabel #f #t)])
          (send dc draw-text vlabel
                (+ dx (- margin (/ fw 2)))
                (+ dy (- s margin 55 fh))))

        (send dc set-pen (send the-pen-list find-or-create-pen "darkslategray" 6 'solid))
        (define hmargin (* 3 margin))
        (case horientation
          ((south)
           (send dc draw-lines
                 `((,hmargin . ,(- s hmargin))
                   (,hmargin . ,hmargin)
                   (,(- s hmargin) . ,hmargin)
                   (,(- s hmargin) . ,(- s hmargin)))
                 dx dy))

          ((north)
           (send dc draw-lines
                 `((,hmargin . ,hmargin)
                   (,hmargin . ,(- s hmargin))
                   (,(- s hmargin) . ,(- s hmargin))
                   (,(- s hmargin) . ,hmargin))
                 dx dy))

          ((east)
           (send dc draw-lines
                 `((,(- s hmargin) . ,hmargin)
                   (,hmargin . ,hmargin)
                   (,hmargin . ,(- s hmargin))
                   (,(- s hmargin) . ,(- s hmargin)))
                 dx dy))

          ((west)
           (send dc draw-lines
                 `((,hmargin . ,hmargin)
                   (,(- s hmargin) . ,hmargin)
                   (,(- s hmargin) . ,(- s hmargin))
                   (,hmargin . ,(- s hmargin)))
                 dx dy)))
        
        (send dc set-font old-font)
        (send dc set-text-foreground old-text-foreground)
        (send dc set-pen old-pen))
      s s))

(define blank (dc (lambda (dc x y) (void)) s s))

(define f0 (geoid-face-pict "0" "y⁺z⁺" "uv" 'south))
(define f1 (geoid-face-pict "1" "z⁺x⁻" "vu" 'west))
(define f2 (geoid-face-pict "2" "y⁻x⁻" "uv" 'south))
(define f3 (geoid-face-pict "3" "y⁻z⁻" "vu" 'west))
(define f4 (geoid-face-pict "4" "z⁻x⁺" "uv" 'south))
(define f5 (geoid-face-pict "5" "x⁺y⁺" "vu" 'west))
                            
(define full-pict
  (inset (vc-append
          0
          (hc-append 0 blank blank f4 f5)
          (hc-append 0 blank f2 f3 blank)
          (hc-append 0 f0 f1 blank blank))
         5))

(define (save-pict the-pict name kind)
  (define bm (pict->bitmap the-pict))
  (send bm save-file name kind))
  
(define (pict->svg pict inset file-name)
  (let* ((w (+ inset inset (pict-width pict)))
         (h (+ inset inset (pict-height pict)))
         (dc (new svg-dc% [width w] [height h]
                  [output file-name]
                  [exists 'truncate/replace])))
    (send dc start-doc "export to file")
    (send dc start-page)
    (draw-pict pict dc inset inset)
    (send dc end-page)
    (send dc end-doc)))

```